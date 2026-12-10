---
title: "Evaluation became a research field this year. Now what?"
excerpt: "NeurIPS 2026 gave evaluation its own track. The best papers in it share an uncomfortable message: most of our numbers are a sample of one."
date: 2026-12-10
permalink: /posts/2026/12/evaluation-became-a-field/
tags:
  - Evaluation
  - NeurIPS
---

For most of the time I've worked on evaluation, it has been treated as plumbing. A benchmark could be a contribution. How you *measured* with it was usually a paragraph in the appendix.

NeurIPS 2026 renamed its Datasets & Benchmarks track to **Evaluations & Datasets**. It received 3,757 submissions and accepted 970. About 771 of those submissions were about evaluation methodology itself rather than new test sets.[^track] That's a lot of people who decided the measuring was the interesting part.

I've spent the week reading the papers that won attention in that corner of the conference. What they share isn't a new benchmark or a new metric. It's a more unsettling point: a lot of what we report is a sample of size one, and we rarely know how big the spread around it is.

## One reasonable choice can reverse a finding

The paper I keep thinking about is the track's best-paper runner-up, *Are Evaluation Outcomes Artifacts of Design Choices?*[^design] The authors took 40 published studies of bias in LLM resume screening and broke their designs into 46 dimensions: prompt wording, input format, which names signal which group, how scores get compared. Then they recombined those choices into 1,134 evaluations.

In some settings, changing a single choice reversed the original conclusion up to 26% of the time. These weren't careless choices. They were the kind of decision two careful researchers make differently without either being wrong.

The hopeful part is that the fragility has structure. A model fit on the design space predicted results for held-out designs with a mean R² of about 0.77, and the authors argue for *predictive evaluation*: knowing in advance which findings will survive a change of harness.

I find this both obvious and hard to act on. Obvious, because anyone who has run an LLM judge with two prompt templates has seen rankings move. Hard, because varying the design is expensive, and a single clean number is what everyone downstream wants. But if a comparison between two models, or two judges, only holds for the one configuration you tried, it isn't really a finding about the models.

## Rankings have threat models, and benchmarks expire

Two orals make a useful pair.

*Leaderboard Hacking*[^hack] shows how cheaply arena-style leaderboards can be moved. Strategic voting lifts a model up to 20 places, including through votes in battles it isn't part of. Strategic prompting, with as few as 500 prompts aimed at a slice where the target does well, moves it up to 15. Combined with nominating weak models for it to beat, up to 45. The authors' structural point is the one that stays with me: Bradley-Terry reduces to a Borda count, so every known weakness of that voting rule carries over to open-vote evaluation.

The *Benchmark Health Index*[^bhi] turns the question around and grades the benchmarks: how well they still separate models, how much headroom is left, and whether capable models still bother to report them. Saturated benchmarks average 0.23 on its scale. Active frontier ones average 0.61.

Neither problem is new. What's new is that both now come with numbers, which makes them harder to wave away. An open leaderboard is an attack surface. A static test set has a shelf life. Both need a maintenance plan, not just a launch.

## The review process ran its own judge-validity experiment

The main track grew 42%, to 30,709 submissions. Reviewers weren't allowed to use LLMs, so each PDF carried a hidden watermark, and reviews that reproduced it were flagged. About 0.6% of reviewers and 1% of area chairs were caught, and 550 papers were desk-rejected.[^review]

The detail I found most interesting was buried: when the position-paper track compared the watermark against an AI-text detector, the two disagreed badly. Two plausible detectors, weak agreement, and no ground truth to settle it. That's the LLM-as-judge validity problem in miniature, playing out in the conference's own operations.

## Spend expert attention where it changes the answer

The most transferable idea I saw isn't about language models at all. *Targeted review*[^targeted], one of the main-track best papers, asks which automated wildlife detections an ecologist should check by hand. Not a random sample, and not whatever the classifier is least sure about, but the items expected to move the *final estimate* the most. Then stop once another review no longer pays for itself. On acoustic surveys this took a median of 35 expert reviews per species, against 130 for the best baseline.

Replace "ecologist" with any domain expert and "occupancy estimate" with "error rate", and this is the human-review budgeting problem that every applied evaluation team has. Most of us still sample uniformly.

## What I'm left with

This year's Test of Time award went to *Equality of Opportunity in Supervised Learning* (Hardt, Price and Srebro, 2016). It's remembered as a fairness paper, but at its core it's about measurement: deciding what to measure, and what to do once you have. Ten years on, the resume-screening paper above is showing how fragile those measurements can be in practice. That feels like the right arc.

Giving evaluation its own track was the easy part. The harder part is what it implies for ordinary practice:

- A single harness, prompt and judge is one draw from a design space. Report the spread, or at least say what you didn't vary.
- A ranking needs a threat model, and a benchmark needs a retirement plan.
- Expert review is a budget, and it can be spent well or badly.

None of this is glamorous. But it's the difference between a number and a measurement, and I think we're about to be asked for the second one much more often.

*I also made an [interactive guide to NeurIPS 2026](/neurips-2026/) for people working on evaluation or health AI, with paper breakdowns and data on who published what.*

[^track]: [Reflections on the NeurIPS 2026 Evaluations & Datasets track](https://blog.neurips.cc/2026/12/04/reflections-on-the-neurips-2026-evaluations-datasets-track/).
[^design]: Meister, Barocas, Wallach, Wortman Vaughan, Hashimoto et al. [Oral page](https://neurips.cc/virtual/2026/oral/138977). I'm working from the abstract and the talk.
[^hack]: Fleisig, Baumann, Hadfield-Menell and Hovy. [arXiv:2611.14769](https://arxiv.org/abs/2611.14769).
[^bhi]: Zhu et al. [arXiv:2602.11674](https://arxiv.org/abs/2602.11674).
[^review]: [Reflections on the NeurIPS 2026 main-track review process](https://blog.neurips.cc/2026/12/04/reflections-on-the-neurips-2026-main-track-review-process/).
[^targeted]: Haucke, Harrell, Kay, Clapp and Beery. [arXiv:2609.25657](https://arxiv.org/abs/2609.25657).
