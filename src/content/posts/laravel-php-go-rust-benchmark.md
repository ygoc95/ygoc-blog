---
title: "Laravel in PHP, Go, and Rust: Same App, Three Runtimes"
description: "I built the exact same app on all three to see what actually holds up past /ping."
date: 2026-12-03
tags: [laravel, php, go, rust, benchmarks, engineering]
draft: false
---

Whenever a framework branches out into new runtimes, the internet immediately splits into two camps. One side posts a `/ping` screenshot claiming Rust just deleted every other language from existence. The other side rolls its eyes and says synthetic benchmarks don't matter because real apps talk to databases.

I'm not going to argue in the abstract. I got curious and decided to test **Laravel PHP** (v13.45 on PHP 8.6), **Laravel Go** (v0.1.1 on Go 1.27), and **Laravel Rust** (v0.1.5 on Rust 1.100) by building the exact same app—**PulseBoard**, a small publishing API + SSR frontend—across all three.

No shortcuts, no Hello World cherry-picking. All three apps implement the same 8 endpoints on top of the exact same SQLite WAL database (6,050 seeded rows: 50 users, 1,000 articles, 5,000 comments):

- Raw `/ping` and a 30 KB JSON compute payload
- ORM detail reads with eager-loaded relations (`user` + 5 comments)
- Paginated filtered lists with `withCount`
- Database-backed cache reads
- Validated `POST` writes with unique-slug checks
- Server-side rendered HTML (25 articles per page)
- CPU-bound Bcrypt-8 hashing
- A realistic 100-VU mixed traffic profile combining reads, SSR, and writes

Before running a single load test with `k6`, I verified strict functional parity across all stacks—same row counts, same top article IDs, and even identical SHA-256 checksums on the compute endpoint. Everything ran locally on the same Windows 11 box (Intel i5-12500, 12 threads). For PHP, I tested both the standard dev server and **Octane + RoadRunner** with 12 workers—spoiler: standard single-threaded PHP sits at 79–167 RPS, so Octane is the only fair production baseline here.

## First, the Raw Speed Tier

Let's get the obvious part out of the way. When you strip away heavy database work and measure pure HTTP handling, cache lookups, JSON serialization, and single-record ORM reads at 50 concurrent users, compiled runtimes do exactly what you'd expect.

![High-throughput workloads comparing Laravel Rust, Laravel Go, and Laravel PHP Octane across Ping, DB Cache, JSON Compute, and ORM Detail Read](/images/posts/laravel-benchmark/01-fast-tier-rps.png)

Rust hits **77,242 RPS** on `/ping` and **50,535 RPS** on warm DB cache reads. Go sits comfortably in the middle at **30,217 RPS** and **22,193 RPS**. PHP Octane, even with 12 RoadRunner workers humming, lands at **3,416 RPS** and **2,858 RPS**.

Even on a 30 KB JSON payload (`L2`), Rust pushes nearly **30k RPS**—about 3.3× faster than Go and 9× faster than PHP Octane. Zero surprise there: once you remove an interpreted runtime and multi-process IPC between RoadRunner and PHP workers, the ceiling shoots way up.

> "Okay, but what about real workloads?"

This is the part I actually cared about. The moment you bring in template rendering, paginated queries with subqueries, validated writes, and password hashing, that massive 20× gap shrinks fast.

![Real-world workloads comparing SSR HTML, 100 VU Mixed Traffic, Paginated ORM Lists, Validated Writes, and Bcrypt-8](/images/posts/laravel-benchmark/02-realworld-rps.png)

A few things stood out immediately:

- **SSR HTML (`L7`) is way closer than you'd think.** Rust hits **4,430 RPS**, Go hits **3,858 RPS**, and PHP Octane with compiled Blade views hits **1,672 RPS**. Blade on Octane is genuinely solid.
- **Mixed realistic traffic (100 VUs)** is probably the single best proxy for a real service: Rust leads at **2,643 RPS**, Go is right behind at **2,128 RPS**, and PHP Octane lands at **371 RPS**. That's still a ~6–7× advantage for Go and Rust over Octane.
- **The surprise plot twist on writes (`L6`)**: Rust does **1,971 RPS** and PHP Octane does **671 RPS**—both with 0% errors—while **Go drops to 318 RPS** with a 0.15% `SQLITE_BUSY` error rate. That's not a Go language problem; it's a driver trade-off. `go.laravel.com` uses pure-Go `modernc.org/sqlite` (zero-CGO, super easy to build anywhere), whereas PHP PDO and Rust `sqlx` talk to native C `libsqlite3`. Under concurrent SQLite write contention, that difference shows up immediately. Put PostgreSQL behind all three and Go won't have that bottleneck.
- **Bcrypt (`L8`) is the great equalizer.** Go (416 RPS), Rust (413 RPS), and PHP Octane (369 RPS) all finish within ~12% of each other. Once CPU-bound crypto dominates the request, your framework barely matters.

## What Happens Under Load (1 → 200 VUs)

Throughput numbers look nice in tweets, but tail latency (`p99`) is what your users actually feel when traffic spikes.

![Concurrency scaling from 1 to 200 virtual users showing Ping p99 latency and Paginated ORM throughput](/images/posts/laravel-benchmark/03-scaling-latency.png)

On `/ping`, Rust is kind of ridiculous—it draws an almost completely flat line all the way to 200 concurrent users, holding **7.8 ms p99** while still pushing ~74k RPS. Go's p99 climbs to **140.9 ms** at 200 VUs, and PHP Octane reaches **178.5 ms**.

On the DB-heavy paginated endpoint (`L4`), though, look at the right chart: Go keeps scaling and basically catches Rust at 200 VUs (**2,775 RPS** vs **2,825 RPS**), while PHP Octane flattens out around **326 RPS**.

## The Part That Actually Shows Up on Your Cloud Bill

IMO, this is the most practical chart in the whole test. Most apps will never need 77,000 requests per second. Every team, however, pays for RAM and CPU.

![Resource efficiency comparing idle and peak RAM footprint and CPU-seconds per 10,000 mixed requests](/images/posts/laravel-benchmark/04-memory-cpu-efficiency.png)

Because PHP Octane relies on a supervisor (`rr.exe`) plus 12 separate PHP worker processes, it idles at **664 MB** and climbs to **945 MB** under load. Meanwhile, Go and Rust both idle around **31–32 MB**, peaking at **96 MB** (Go) and **122 MB** (Rust) at 100 concurrent users.

CPU efficiency tells the exact same story. On 100-VU mixed traffic, handling 10,000 requests costs **39.1 CPU-seconds** on Go, **40.8 CPU-seconds** on Rust, and **261.3 CPU-seconds** on PHP Octane. That's roughly **8–10× less RAM** and **~6.5× less CPU** for the same work. Even at modest traffic, that's the difference between packing services onto tiny instances versus constantly bumping container limits.

## Developer Experience (Because You Still Have to Ship)

Performance isn't free. You don't just run benchmarks—you edit code, run tests, wait for builds, and deploy all day.

![Developer experience metrics comparing cold start time, build and optimize times, and deploy artifact sizes](/images/posts/laravel-benchmark/05-developer-experience.png)

This is where the trade-offs get real:

- **Go wins the daily loop hands down.** A **0.36s** incremental build, **1.99s** feature test suite, **48 ms** cold start, and a single **36 MB** binary. It feels almost as snappy to iterate on as a scripting language, while deploying like a systems binary.
- **Rust makes you pay the compile-time tax.** You get the same **48 ms** cold start and an even smaller **32.4 MB** binary—and honestly, I was surprised that my custom Rust app code ended up at **454 lines**, the exact same count as PHP (Go was 549 lines). The catch? **139 seconds** for a clean release build, **13.8 seconds** for an incremental release rebuild, and **8.27 seconds** to run the feature tests.
- **PHP takes 2.2 seconds to cold-start Octane** and ships **~140 MB** with `vendor/` and RoadRunner. On the flip side, there's zero compilation during local dev, and you get a decade-plus ecosystem of packages, docs, and battle-tested tooling that no benchmark script can measure.

## At a Glance

![Executive summary scorecard comparing Laravel PHP Octane, Laravel Go, and Laravel Rust across 8 key metrics](/images/posts/laravel-benchmark/06-summary-scorecard.png)

> "So which one should you actually pick?"

Depends on what bottleneck you're actually fighting—not the one you imagine having at 10 million users.

- **Laravel PHP (Octane)** is still the pragmatic default if you're shipping a product today. Laravel Go and Rust are still very early (`0.1.x`). If your team already knows Laravel and wants the full ecosystem without hitting edge-case rough spots, PHP + Octane will take you much further than people on Twitter like to admit.
- **Laravel Go** hits a seriously compelling sweet spot. You get 5–7× more real-world throughput than Octane, nearly 10× lower RAM, sub-50 ms cold starts, and sub-second incremental builds. Once the framework matures (and paired with Postgres instead of pure-Go SQLite for heavy writes), it's hard not to like this balance.
- **Laravel Rust** is the clear monster when raw throughput, ultra-tight `p99` tail latency, and predictable memory under heavy concurrency are actual requirements. Just go in knowing your CI pipelines and local rebuilds are going to feel heavier.

In other words, there's no magic winner here—just a much clearer picture of what you gain and what you trade away when you swap the runtime underneath the same Laravel mental model.
