---
title: "NeurIPS 2026: the year evaluation became a research field"
excerpt: "A dedicated evaluation track, a best-paper runner-up showing one design choice can flip a conclusion, and leaderboards that can be gamed by 45 places. My read of NeurIPS 2026 through an evals lens."
date: 2026-12-10
last_modified_at: 2026-12-10
permalink: /posts/2026/12/neurips-2026-evals/
categories:
  - Blog
tags:
  - Evaluation
  - LLM-as-judge
  - Benchmarks
  - NeurIPS
toc: true
toc_sticky: true
---

I work on evaluation: deciding whether a model's output can be trusted, and whether the number we report about it means what we think it means. For years that work has had no clear home at the big venues. Benchmarks counted as research. How you *measure* with them mostly didn't.

NeurIPS 2026 changed that. Here is what I think matters this year, written from the evaluation side of the room. The conference runs until December 13 across Sydney, Atlanta and Paris, so this is a mid-conference read and I'll update it.

## The headline: evaluation got its own track

The old Datasets & Benchmarks track is now the **Evaluations & Datasets** track. The rename changes what counts as a contribution: evaluation methods, metrics, tools and audits are now research contributions on their own, not just supporting material for a new dataset.

The track received 3,757 submissions, more than 80% up on last year, and accepted 970 (25.8%). Here is how the submissions split, according to the [track chairs' report](https://blog.neurips.cc/2026/12/04/reflections-on-the-neurips-2026-evaluations-datasets-track/):

| Contribution type | Share of submissions |
|---|---|
| Benchmarks | ~36% |
| Datasets | ~27% |
| Evaluation methodology & metrics | ~21% (771 papers) |
| Evaluation tools & infrastructure | ~9% |
| Reproducibility & auditing | ~4% |

Two details stand out. First, 771 submissions were about *methodology*, not new test sets. That's a community, not a niche. Second, human-centred evaluation had the highest acceptance rate in the track, at 38%. Reviewers rewarded work that asks how evaluation relates to what people actually experience.

The main track agrees. In my rough count of accepted-paper titles, the share mentioning evaluation roughly doubled (about 2% to 4%), "benchmark" rose from about 3.9% to 5.1%, and "agent" more than doubled (3.7% to 7.9%). "Reasoning" fell for the first time I can remember. Agents and evaluation together are the fastest-growing corner of the field.

## The paper I'd make everyone read: design choices flip conclusions

The best-paper runner-up in the evaluation track, from Meister, Barocas, Wallach, Wortman Vaughan, Hashimoto and colleagues, asks a question every eval engineer has quietly worried about: **would my conclusion survive if I'd made a different reasonable choice?**

They took 40 published studies of bias in LLM resume screening and broke their designs into 46 dimensions: prompt wording, input format, which names signal race or gender, how scores are compared, and so on. Then they recombined those choices into 1,134 evaluations. In some settings, **changing one choice reversed the original conclusion up to 26% of the time**. Choices that look interchangeable sometimes produced opposite findings.

The hopeful part is that the fragility has structure. A model trained on the design space predicted results for held-out designs with a mean R² of about 0.77. The authors propose *predictive evaluation* as a goal: knowing in advance which findings will transfer across designs.

My takeaway for practitioners: a single number from a single harness is a sample of size one from the design space. If you compare two LLM judges, two prompts, or two models, the comparison is only as strong as the choices you *didn't* vary. "We ran it with three prompt templates and the ranking held" belongs in more papers and internal reports.

(Caveat: I'm working from the abstract and the oral. The full paper is on OpenReview.)

## Leaderboards can be gamed, and benchmarks expire

Two orals go well together because they give opposite answers to "can a ranking be trusted?"

**[Leaderboard Hacking](https://arxiv.org/abs/2611.14769)** (Fleisig, Baumann, Hadfield-Menell, Hovy) attacks arena-style leaderboards that turn pairwise votes into rankings with Bradley-Terry. They show three cheap attacks:

- **Strategic voting** moves a model up to 20 places. That includes votes in battles the target isn't in, because weakening rivals lifts the target.
- **Strategic prompting** moves a model up to 15 places with as few as 500 prompts: send prompts in a slice where the target shines. One model went from 33rd to 18th by prompting in Hungarian.
- **Strategic nomination**, adding filler models the target beats, combined with prompting moves a model up to 45 places.

Their point is structural: Bradley-Terry reduces to a Borda count, so its known voting-theory weaknesses carry over to any open-vote evaluation. Proposed defenses (harmonic reweighting, verified voters, stratified prompts) help but don't close the gap.

**[The Benchmark Health Index](https://arxiv.org/abs/2602.11674)** (Zhu et al.) goes the other way: instead of grading models, it grades benchmarks. It scores 158 benchmarks across 117 model reports on three things: how well they separate models, how much headroom is left, and how widely capable models still report them. Humanity's Last Exam scores healthiest (0.68). MMLU, GSM8K, HellaSwag and HumanEval sit near the bottom. Known-saturated benchmarks average 0.23 against 0.61 for active frontier ones.

Together: rankings from open votes can be manipulated, and static test sets have a shelf life. Neither problem is new, but both now come with numbers. If you maintain internal eval sets, a "health" check on separation and headroom is an easy habit to steal.

## The review process was itself an evaluation experiment

The [program chairs' report](https://blog.neurips.cc/2026/12/04/reflections-on-the-neurips-2026-main-track-review-process/) is worth reading as an evals document.

Main-track submissions jumped 42%, to 30,709. Reviewers weren't allowed to use LLMs, so every submission PDF carried a hidden prompt-injection watermark; reviews that reproduced the watermark phrases were flagged. The trap caught about 1% of area chairs and 0.6% of reviewers, and led to 550 desk rejections.

The interesting part is the failure analysis. The position-paper track compared the watermark to an AI-text detector and found they **disagreed badly**, which the chairs called "concerning." That is the LLM-as-judge validity problem in miniature: two detectors, both plausible, little agreement, and no ground truth to settle it. A randomized experiment on AI-assisted reviewing (11,115 reviews) reports results at the conference. I'll add it here when it's out.

## Spending the expert budget where it moves the answer

One main-track best paper isn't about LLMs at all, but it's the most transferable idea I saw. **[Targeted review](https://arxiv.org/abs/2609.25657)** (Haucke, Harrell, Kay, Clapp, Beery) asks which AI detections, from camera traps and audio sensors, an ecologist should hand-check.

Their answer: don't review at random, and don't review whatever the classifier is least sure of. Review the items expected to change the *final estimate* the most, update, and stop when another review stops paying for itself. On acoustic surveys they needed a median of 35 expert reviews per species against 130 for the best baseline.

Swap "ecologist" for any domain expert and "occupancy estimate" for "model error rate," and this is the human-review budgeting problem every applied eval team has. Most of us still sample uniformly.

## Who is publishing on evaluation

Counting by author affiliation in NeurIPS's accepted-paper data (rough: keyword matches on titles, so treat small gaps as noise), about 10% of all titles are about evaluation, benchmarks, judges or metrics. Some organizations run well above that:

- **Anthropic** (~21% of its 38 papers), mostly evaluation as a safety tool: honesty beyond truthfulness, lie-detector benchmarks, and a position paper arguing semantic uncertainty measures disagreement, not reliability.
- **Microsoft** (~19% of 196), the most evals-heavy large company, including the design-choices paper above and process-level evaluation of discovery agents.
- **OpenAI** (~23%, but of only 13 papers), so I wouldn't read much into it.
- **Google DeepMind and Amazon** (~14% each). Google has a paper on rubric generation for LLM judges and reward models. Amazon co-authored, with Meta, an oral on the statistics of computer-use agent evals ("at the edge of the statistical precipice").

There's also a quieter pattern in applied domains: of the roughly 30 company papers with clinical titles, about a third are benchmarks or audits rather than new models. In high-stakes settings, the measurement work is a large share of the research.

## New since my first pass

A few things I've added since December 9:

- **Test of Time went to a measurement paper.** This year's [Test of Time award](https://neurips.cc/virtual/2026/loc/sydney/test-of-time-award) honors *Equality of Opportunity in Supervised Learning* (Hardt, Price, Srebro, 2016). It's remembered as a fairness paper, but at its core it's an evaluation paper: it defines a criterion for what to measure and shows how to adjust a predictor once you've measured it. Ten years later, the resume-screening paper above is studying how fragile those same measurements are.
- **The evals workshops are this weekend.** The ones I'm watching are *Can We Trust AI Evaluation?* (construct validity, contamination, when offline evidence is enough to deploy), *Building Reliable Evaluation for Language Models*, which plans a model-card-style disclosure template for LLM judges, a workshop on evaluating interactive agents (validating user simulators, trajectory-level metrics), and a *Predictive AI Evaluation* competition. That competition puts the design-choices paper's proposal into practice: predict how a system will score on questions it hasn't been tested on. ([Sydney](https://neurips.cc/virtual/2026/loc/sydney/events/workshop) and [Atlanta](https://neurips.cc/virtual/2026/loc/atlanta/events/workshop) workshop lists.)

## What I'm taking away

1. **Evaluation is now a research area, not a service function.** The track rename and the 771 methodology submissions are the evidence. Expect "how was this measured?" to become a standard reviewer question.
2. **Robustness to design choices is the new baseline.** One harness, one prompt, one judge is a single draw. Report the spread.
3. **Rankings need threat models.** Open leaderboards are attack surfaces, and static benchmarks expire. Both need maintenance plans.
4. **Human review is a budget, and it can be optimized.** Spend it where it changes the estimate.

These are the questions I spend my days on. I'll have more to say about them soon.

*If you're working on eval reliability, LLM judges or benchmark design and want to compare notes, reach out.*

## Sources

- NeurIPS 2026 [Evaluations & Datasets track report](https://blog.neurips.cc/2026/12/04/reflections-on-the-neurips-2026-evaluations-datasets-track/) and [main-track review report](https://blog.neurips.cc/2026/12/04/reflections-on-the-neurips-2026-main-track-review-process/)
- [NeurIPS 2026 Best Paper Awards](https://blog.neurips.cc/2026/12/08/neurips-2026-best-paper-awards/)
- [Are Evaluation Outcomes Artifacts of Design Choices?](https://neurips.cc/virtual/2026/oral/138977) (oral page)
- [Leaderboard Hacking](https://arxiv.org/abs/2611.14769), [Benchmark Health Index](https://arxiv.org/abs/2602.11674), [Targeted review](https://arxiv.org/abs/2609.25657)
- [Test of Time award session](https://neurips.cc/virtual/2026/loc/sydney/test-of-time-award)
- NeurIPS 2026 [accepted-paper data](https://neurips.cc/static/virtual/data/neurips-2026-orals-posters.json): title and affiliation counts are my own, by keyword and name matching, so treat them as approximate
- [AINews / Latent Space NeurIPS 2026 field report](https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/)
