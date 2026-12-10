---
title: "CV"
permalink: /cv/
layout: page-clean
redirect_from:
  - /resume
---
{% assign p = site.data.profile %}
<p><a class="cvpdf" href="{{ p.cv_pdf | relative_url }}">Download the PDF version →</a></p>

## Experience

**Machine Learning Engineer III**, Truveta · Oct 2025 – present
- Built the organisation's first LLM-as-judge pipeline for information extraction. It became the reference architecture other teams adopted for their own evaluation systems; I now advise those teams.
- Cut model shipping time from about three months to under one by removing manual review as the bottleneck, while keeping subject-matter-expert review for industry-mandated cases.
- Extended the framework into a training-data engine: cleaner supervision for teacher models, and evaluation of student-model outputs in the same pipeline.
- Led an org-wide shift from reactive to proactive delivery, sponsored by the CPO and CTO: a library of deployable models that exploits shared structure across related extraction tasks, removing per-task fine-tuning and cutting customer turnaround by about 71%.

**NLP Data Scientist**, Norstella · Nov 2023 – Sep 2025
- Primary NLP specialist on the Real-World Data team, leading NLP over health records and claims data.
- Designed privacy-aware LLM systems with pharmaceutical partners to identify high-risk patients and extract key clinical information.
- Architected domain-adapted LLM pipelines for information extraction and biomarker identification using fine-tuning and prompt optimisation.
- Led the organisation's first large-scale, multi-purpose disease diagnosis models over longitudinal records.
- Norstella Innovation Recognition Award, 2024.

**NLP Research Engineer**, Harvard Medical School & Boston Children's Hospital · Jul 2022 – Oct 2023
- Domain-adaptable models for surgical information extraction and clinical decision support, using weak supervision, continued pre-training and fine-tuning under data scarcity.
- Published a domain adaptation framework at BioNLP @ ACL 2023 that improved fine-tuning efficiency by about 32% and performance by 27% across tasks.

## Education

**M.S. Computer Science**, University of Massachusetts Amherst · 2020 – 2022
Research in NLP and machine learning for domain adaptation (IESL).

**B.Sc. Information Systems & Advanced Analytics**, Singapore Management University · 2015 – 2019

## Publications

{% for pub in p.publications %}
- {{ pub.authors }}. **{{ pub.title }}**. *{{ pub.venue }}*, {{ pub.year }}.{% for l in pub.links %} [{{ l.label }}]({{ l.url }}){% endfor %}
{% endfor %}

## Service

{% for s in p.service %}- {{ s }}
{% endfor %}

## Skills

Python, PyTorch · LLM fine-tuning, evaluation and LLM-as-judge systems · GPT, LLaMA, Mixtral and BERT model families
