# Alexander Egger

[alex-egger.github.io](https://alex-egger.github.io) · [Résumé, one page (PDF)](https://alex-egger.github.io/alexander-egger-resume.pdf) · [alexegger117@pm.me](mailto:alexegger117@pm.me)

AI / agent engineer in Kansas City. I build agent harnesses. The model is the easy part. A harness
is the code around a model: which tools it can call, what it has to ask before doing, how much it's
allowed to spend, and how you know the job actually got done. I was the founding engineer at
[PlanSmart](https://alex-egger.github.io/plansmart/), which read building plans and sent back a
compliance report. Now I write [refinery](https://github.com/alex-egger/refinery), an open-source
coding agent in Rust that runs in your terminal. Most of the work is in what happens when things go
wrong: a model that won't stop, a job that hangs, a page that costs a dollar.

**Open to AI engineering roles and contract work. Remote, on-site, or relocated.** Defense,
manufacturing and banking are where I'd most like to be, and I'm open to agentic work anywhere.
U.S. citizen, eligible for a DoD security clearance.

**About these repositories.** The account is new; the work isn't. I started refinery in
mid-September, after iterating on prototypes since July, and kept it private until it was usable.
The first commit is that code arriving, and everything after it is the work since I opened it up.
The other repositories went the same way, and the earlier work was the company's or private, so
none of it is here.

refinery, lembas and istari were all built with AI assistance, and I still write code in each by
hand, less and less of it as the models get better. Pure vibe coding costs problem-solving capacity
and coding ability.
[A randomized trial of developers learning a new library](https://arxiv.org/abs/2601.20245) found
that AI use impaired their conceptual understanding, code reading and debugging, and that the ones
who delegated the whole task gained some speed and lost the learning.
I would rather keep my skills and judgement sharp.

What I do is the part around the model: which tools exist, what each one is allowed to do, what a
program has to check instead of a model's word, and what happens when a run goes wrong. The design
is in
[docs/ARCHITECTURE.md](https://github.com/alex-egger/refinery/blob/main/docs/ARCHITECTURE.md), and
what still fails open is listed in refinery's README.

## Repositories

- **[refinery](https://github.com/alex-egger/refinery)**: a coding agent for your own machine, in
  Rust. 76 workspace-sandboxed native tools. 157k lines, 1,366 tests, no unsafe. 5 ms to start,
  14 MB peak memory, 59 MB binary. Its changes land only through a verified merge queue, a report's
  citations are checked by a program with no model in the loop, and it publishes what it cannot do.
- **[lembas](https://github.com/alex-egger/lembas-mcp)**: small, dense Model Context Protocol
  servers in Rust. Typed answers with a byte ceiling that says what it left out; nine tools over
  `/proc` and `/sys`, read-only by construction. 62 tests across the workspace, MIT.
- **[istari](https://github.com/alex-egger/istari)**: local-first ReAct agents on llama.cpp, with a
  benchmark that measures the machine they run on: which weights fit, which models really call
  tools, how throughput scales with slots, threads and concurrency. Six models measured, 212 tests.

## Writing

- [How refinery works](https://alex-egger.github.io/refinery/): the harness, the guardrails and the
  swarm, with the benchmarks.
- [How PlanSmart worked](https://alex-egger.github.io/plansmart/): the platform I built as its
  founding engineer, for most of its life the only one, from review through permitting.
