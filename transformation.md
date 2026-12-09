# Moving a Testing Org Forward

**Phil McNeely**

[How to Work With Me](README.md) | [Testing Philosophy](philosophy.md) | [How I Lead](leadership.md) | [Career Story](career.md) | [Business Impact](impact.md)

I've been through this change more than once: manual to automated, outsourced to context-driven, QA to CI/CD, testing at the end to quality in the pipeline, and now AI. The tools change. The way I run the transition mostly doesn't.

## How I run it

**Assess the landscape first.** Talk to the people doing the work and see what's already there before deciding anything. Most of the engineers stay, at least at first — the work isn't going away.

**Pick a standard, and pick it with the neighbors.** One framework, chosen by consensus with the other teams so we end up with a common one across everything we can. The point is standardization and speed of delivery: one way of working means engineers can move between teams and be productive on day one, and fixes and patterns spread instead of being rebuilt five times. Consensus is how we get there, not a reason to stall: if the teams can't agree, we keep at it until we do, because "everyone keeps their own" isn't one of the options. Then decide whether the existing framework is worth reusing or carries enough tech debt to start over. With AI help, a working Playwright framework is days, not months.

A standard doesn't mean we stop innovating. Try new tools, run the POC, bring back what you learned. But moving the standard has to earn its way: a measurable reason — speed, stability, cost, coverage — that's bigger than the cost of migrating everyone. New and interesting isn't a reason on its own.

**Guardrails before scale.** A shared framework can be destabilized like any production codebase. Before everyone writes tests — especially AI-written tests — put the review, governance and CI in place, codify the rules in hooks the AI has to follow, and make sure the tests run, and run fast.

**Start with a couple of teams.** A POC or two shows people what the change feels like before it's everyone's job.

**Meet people where they are.** Testers who've only tested manually are often afraid of automation. The message is simple: testing has to go faster, growth is part of the job, and here's how this makes your life better. I can teach anyone automation. For 11 years I taught it to recently retired veterans whose computer experience was Google, Amazon and email — if I can do it with them, I can do it with a tester who already knows the product. Testers already think in patterns, and automation is patterns. Some get it in a week and some take months, and I keep coaching either way. The hard case isn't ability, it's someone who doesn't want to make the change. Then we talk about it plainly and work out a transition together, carefully, because they often carry domain knowledge we don't want to lose.

**Make adoption visible.** Three things you can do immediately; show me in standup what worked and what didn't. The first win is "I did it, it worked, everybody should use it." The real win is "I took what you gave me and made it better — here's how," presented by them, to their peers.

**Measure it.** If I didn't measure it, it didn't happen. Adoption, escape rate, time to feedback, regression reliability.

**Tell leadership a truthful story.** What we found, what we prevented, what we changed so it doesn't recur, and what other teams can reuse. When something escapes, that's the story: here's why, here's the guardrail we put in.

## What I don't throw away

The engineering. Every transformation I've led stood on pipelines, frameworks and data I could build and debug myself. And the testing: automation runs the checks, AI writes the drafts, and someone still has to ask *is that actually true?*

## Where I've done it

- [HomeAway](impact/homeaway/) — outsourced testing partners to context-driven testing ([CAST 2015](career.md)); the testing org to owning the CI/CD platform
- [Expedia](impact/expedia.md) — Release Resiliency across teams that didn't report to me
- [FullStory](impact/fullstory/) — quality gates in the pipeline; embedded testers to a center of excellence; weekly releases to continuous daily releases; CI pass rate 52% to 77%
- [Western Union](impact/western-union.md) — QE Shared Services (team MVP award)
- [Veterans4Quality](impact/veterans4quality.md) — 11 years teaching automation to people new to it

---

Have feedback? [Open an issue](https://github.com/philmcneely/how-to-work-with-me/issues/new/choose).
