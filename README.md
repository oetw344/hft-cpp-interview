# hft c++ interview prep: what the onsite actually tests, why LeetCode wins don't transfer, and where to spend your prep budget (six question areas, a 6-week plan, and documented pricing)

HFT and quant C++ hiring runs on two filters, and they test completely different things. The online assessment is still a standard algorithmic screen, usually in a language you choose. The C++ depth starts at the phone screen and gets serious onsite, where latency budgets are tighter and the expectations around C++, Linux, and concurrency go well past what grinding LeetCode prepares you for. One structural detail tells you a lot: the system design rounds are shaped like a real trading stack, market data ingest → strategy → risk checks → execution, not a generic "design Twitter" exercise.

The payoff for clearing both filters is real. AlgoMonster's own quant course page cites Levels.fyi data putting Hudson River Trading software engineer packages around $450K for entry-level and $600K for senior roles in New York, with the highest reported package at $1M. Not every offer looks like that, but it explains why these interviews are so selective.

> **Quick take:** your prep splits into two layers, and AlgoMonster covers both ends. Its main course condenses LeetCode-style problems into 48 reusable patterns (that's the OA layer), and a Quant SWE course covers the systems layer the onsites actually probe: object lifetime, cache behavior, atomics, sockets, latency measurement, market data and order flow. Pricing documented by third-party reviews in 2026: Pro runs roughly $99–$119/year depending on active promotions, or $459 lifetime. There is no monthly plan and no published refund policy, so read the billing notes below before paying. 👉 [Check AlgoMonster's current plans and prices](https://algo.monster?fpr=li69)

## What the HFT C++ interview actually tests

Across the most current prep guides (two published in October 2026), the onsite topics fall into six areas. Each comes with examples that show up again and again.

**1. Object lifetime and resource management.** A favorite opener: what does `std::move` do? The precise answer is that it does nothing at runtime. It's a cast to an rvalue reference that makes the object eligible to be moved from; whether a move actually happens depends on which overload gets picked. Strong candidates add that moving from a `const` object silently copies. Expect follow-ups on the rule of zero/three/five, and on why `std::vector` sometimes copies elements during reallocation instead of moving them (the library preserves the strong exception guarantee on `push_back`, so a move constructor that isn't `noexcept` forces a fallback to copying). Also know the real cost difference between `unique_ptr` (size of a raw pointer, no runtime overhead with a default deleter) and `shared_ptr` (a separate control block allocation plus an atomic refcount update on every copy, which is contention on a shared cache line when several threads copy the same pointer).

**2. Templates and compile-time programming.** Classic prompts include writing a template metaprogram that computes a factorial at compile time, plus type erasure and compile-time type lists.

**3. The memory model and atomics.** You need the one-sentence version of acquire/release cold: a release store makes every write before it visible to a thread that performs an acquire load reading that value. That pair is enough for most producer-consumer handoffs and is cheaper than the default `seq_cst`. Know CAS on `std::atomic` and when relaxed ordering is acceptable.

**4. Lock-free data structures.** The bounded SPSC (single-producer, single-consumer) ring buffer is close to a guaranteed question at some firms, either to implement or to critique. You're expected to explain the invariants, wrap-around handling, and memory ordering. Know why lock-free isn't automatically faster, know the ABA problem well enough to explain why multi-producer lock-free is much harder, and know what a contended mutex actually costs: an uncontended lock is cheap, but a contended one can trigger a syscall and a context switch, which is an eternity at trading timescales.

**5. Cache behavior and data layout.** The hardware numbers interviewers expect: an x86 cache line is 64 bytes, a predictable branch is nearly free, and a mispredicted one costs tens of cycles. Expect questions on struct alignment and padding, L1/L2/L3 hierarchy, and false sharing, which gets asked precisely because it's invisible in the source code and only visible to someone thinking about the hardware.

**6. Trading system design.** Recurring prompts: design an order book and defend the tradeoff between a tree of price levels and a flat array indexed by price offset; decode a binary market data protocol with zero copies where safe; detect and recover from sequence number gaps; handle conflation (keep only the latest state per symbol when the consumer falls behind). The latency vocabulary matters as much as the architecture: averages hide everything, so talk in percentiles, the p99 and p99.9, and why tail latency is what loses trades. Know why hot paths avoid system calls, use kernel-bypass networking, busy-poll instead of sleeping, and get pinned to isolated cores, plus why firms warm up before the open (cold caches, cold branch predictors, page faults, pre-touched memory).

Some firms also go one layer down into the OS: paging data structures, the page fault interrupt path, and the full journey of an inbound packet from kernel to userspace.

## Why passing LeetCode isn't enough

A reddit post from May 2026 is the clearest reality check on this. The poster had 2 years of C++11 and 2 years of Java at a trading company, could do most LeetCode mediums and some hards, and had read C++ Primer, Effective Modern C++, Effective STL, and the C++17/20 Complete Guides. Yet at firms like HRT and Flow Traders, the next round kept hitting questions they called obscure: SPSC/MC/MP queue variants, the point of memory alignment, compiler behavior in bizarre edge cases.

A self-described 12-year HFT engineer replied, and the reply is worth quoting at length because it reframes the whole prep problem:

> "I have to tell you that they are not considered obscure topics in this domain – they are a bit of the bread and butter in this trade. You should definitely become very familiar with floating point precision and representation (becoming more and more important as AI hardware is racing toward lower precisions). You should be familiar with spinlocks and low-latency IPC."

The same engineer stressed that you need computer architecture regardless of C++: know x86 well enough to discuss things like L2 cache bandwidth, and increasingly NVidia GPU architecture too. C++ itself is a tool toward a goal; sometimes performance requires ripping the C++ apart and replacing it with intrinsics.

Two more uncomfortable truths from that thread. First, the process is opaque by design: "the process is very, very, very, carefully designed to be opaque, for liability reasons." Candidates are compared in batches, so a 3.18 GPA loses to a 3.17 from the same pool, and you will never know the real reason you were rejected. Second, reading a book on jiu-jitsu doesn't make you good at jiu-jitsu. The poster had read most of the canonical books and still described the knowledge as scattered, because none of those books organize it around the hardware and latency questions these interviews ask.

That's the actual gap: the topics aren't obscure, they're just organized around a domain (latency, caches, concurrency on real x86 hardware) that ordinary C++ study never touches.

## How to prepare: build it, break it, benchmark it

The prep guides converge on a method that's more demanding than watching videos, and more effective.

**Write the structures yourself.** The list: `unique_ptr`, `shared_ptr` with weak references, a custom vector, a small-string-optimized string, an SPSC ring buffer, a memory pool allocator, an order book. The reasoning: you understand a structure only after implementing it and finding the bugs.

**Run one false sharing experiment.** Two threads writing adjacent variables in the same cache line versus padded versions, timed. It's a ten-minute experiment, and afterwards you'll explain false sharing from experience instead of from memory, which is a visible difference in an interview.

**Read every code snippet for hidden costs.** Where are the allocations, the copies, the virtual calls, the shared cache lines, the unpredictable branches? This habit is what the "review this hot path" rounds actually test.

**Learn to write an honest microbenchmark.** Prevent the compiler from eliding your work, warm up first, pin threads, and report a histogram rather than a single number. HRT-style prep lists treat "write a correct microbenchmark" as its own exercise.

**Follow a 6-week structure.** A plan published for HRT prep works as a skeleton: weeks 1–4, timed algorithmic problems at 20–35 minutes each, then rewrite each solution once, and practice explaining your approach out loud in a structured way. Weeks 5–6, produce 6–8 written mock designs: market data pipeline, risk engine, order gateway, a lite matching engine. Prepare 2–3 performance stories with concrete metrics for the behavioral round.

**Read the reference books.** Scott Meyers' *Effective Modern C++* for the language, Anthony Williams' *C++ Concurrency in Action* for the memory model and lock-free programming, plus *Computer Systems: A Programmer's Perspective* (Bryant & O'Hallaron), *Operating Systems: Three Easy Pieces* (Arpaci-Dusseau), and Pacheco's *An Introduction to Parallel Programming* for the systems layer.

**Watch one talk.** Carl Cook's CppCon 2017 talk, *When a Microsecond Is an Eternity: High Performance Trading Systems in C++*. Interviewers at several firms have seen it, and its examples are fair game in interviews.

For the systems layer specifically, AlgoMonster's Quant SWE course is built for exactly this transition: it assumes you already have a LeetCode-level algorithm base, then teaches the missing model step by step, ownership, object lifetime, cache behavior, atomics, sockets, latency measurement, and the vocabulary behind market data and order systems, with finance examples kept concrete (an `AAPL` quote, an order, a hot path). 👉 [See the Quant SWE course overview](https://algo.monster/courses/quant/quant_course_introduction?fpr=li69)

One warning that appears in every serious guide: keep your algorithms sharp anyway. The online assessment still filters on standard algorithmic problems, and all the C++ depth in the world is useless if you never reach the onsite.

## AlgoMonster plans and pricing

AlgoMonster keeps the lineup to three tiers: a free plan and two paid Pro plans. Prices move with promotions, and third-party reviewers have caught the site's own pages disagreeing ($119 in one place, $99 in another for the annual plan), so treat the figures below as the documented 2026 range and confirm the live price on the checkout page.

| Plan | What you get | Price | Billing | Buy |
| --- | --- | --- | --- | --- |
| Free | Sample lessons and practice problems; enough to test whether the pattern-and-template format works for you | $0 | None | [Try the free plan first](https://algo.monster?fpr=li69) |
| Pro Yearly | All 48 coding patterns, 231 problems, Speedrun mode, decision flowcharts, interactive code editor, basic system design and behavioral content | $99–$119 per year depending on active promotion (2026 documented range) | Billed annually, auto-renews | [Check the current Pro Yearly price](https://algo.monster?fpr=li69) |
| Pro Lifetime | Same access as Pro Yearly, paid once | $459 list price as of March 2026; moves with seasonal sales | One-time | [See Pro Lifetime pricing](https://algo.monster?fpr=li69) |

Billing details worth knowing before you click buy:

- **No monthly plan exists.** Full access means paying at least a year up front. If you're unsure the format suits you, the free plan is the only low-commitment way to find out.
- **No published refund policy.** A review from October 2026 found the Terms and Conditions page had no refund, cancellation, or renewal section at that time. On AlgoMonster's own forum, one user got a refund by emailing support and another reported the same address never replied. One user reported that cancelling stopped only the next billing period without refunding a charge already taken. If you buy the yearly plan, set a calendar reminder a week before renewal.
- **Not everything is bundled.** At least one quant-related partner course is sold separately, and members get discounts rather than free access on live bootcamps. Confirm what your plan includes before assuming the quant course is covered.
- **Lifetime vs yearly:** at $459 versus roughly $99–$119/year, lifetime pays for itself if you'll use the platform across more than two hiring cycles. For a single, near-term interview window, the yearly plan at the promotional price is the rational pick.

## Other prep resources worth knowing about

Two platforms specialize in the low-latency depth layer, listed here as information only (no verified pricing for either).

**PuzzledQuant** offers a browser-based C++ exercise workspace with a resizable editor, Run/Submit console output, and progress tracking. Its exercise bank covers ownership and memory, concurrency (including a lock-free SPSC queue), compile-time performance, and trading systems (order book, market data conflation, feed gap detection, wire protocol decoding). Some exercises are free, the full set requires premium; its price isn't published in the sources available, so check the site directly. It also has OCaml exercises for anyone targeting Jane Street specifically.

**HackerPrep** maintains an HRT-focused prep package and a searchable question bank of low-latency and concurrency prompts; its public blog includes the 6-week HRT plan summarized above. The HFT-specific content is free to read; the packaged prep is paid.

Both overlap with the Quant SWE course in coverage. The differentiator is format: AlgoMonster is text-and-template based with flowcharts, which suits people who want a structured path from patterns to systems concepts.

## FAQ

**Do I need to master lock-free programming?**
You need acquire/release semantics and a working SPSC ring buffer at minimum, because that combination is the most predictable question in the domain. For multi-producer lock-free structures, you need to know why they're hard (ABA, memory ordering, CAS loops) even if you'd never implement one from scratch on a whiteboard. One reddit commenter put the production-side view bluntly: "You don't use mutex if you care about performance (at least not the std::mutex, prefer std::atomic instead)." The fair interview answer is more nuanced: uncontended locks are cheap, contended locks can cost a syscall, so know when a lock is fine and when it's a disaster.

**What exactly is false sharing?**
Two threads write to different variables that happen to sit in the same 64-byte cache line. The cache coherence protocol ships the entire line between cores on every write, so performance collapses even though the threads share nothing logically. You can't see it in the source code, which is why interviewers like it and why running the ten-minute experiment yourself is the best prep.

**Are those interview questions really obscure trivia?**
The May 2026 reddit thread settled this. The poster thought questions about queue variants and memory alignment were beyond any textbook; the 12-year HFT engineer's verdict was that in this domain they're bread and butter. If you're hitting a wall on these topics, the wall is the roadmap: floating point representation, spinlocks, low-latency IPC, cache behavior, atomics.

## Which path fits you

**If you only need to clear the OA filter:** pattern training is enough. Learn the 48 patterns, drill timed problems for 3–6 weeks, and don't pay for anything beyond the promotional yearly plan. 👉 [See the main course's getting-started overview](https://algo.monster/problems/getting_started?fpr=li69)

**If you're targeting the onsite low-latency rounds:** no single resource closes that gap. The working stack is a structured course for vocabulary and framing (the Quant SWE course), the two reference books (Meyers and Williams), the hand-implementation list, and your own false sharing benchmark. Budget 2–3 months if you're starting from ordinary application-level C++.

**Is the effort worth it?** One long reddit thread from industry-side commenters put the bonus at most HFTs at roughly half to two-thirds of total yearly pay, and listed layoffs over the past five years at 2Sigma, Akuna Capital, Maven, Jump, and Mako. Treat that as community anecdote rather than audited data, but it's a fair counterweight to the headline compensation numbers: the upside is real and so is the volatility.

Before you pay for anything: confirm what the Pro plan actually includes (some quant content is sold separately), set a renewal reminder if you go yearly since there's no published refund policy, and spend an evening on the free plan first to make sure the format works for you. 👉 [Start on AlgoMonster's free plan](https://algo.monster?fpr=li69)
