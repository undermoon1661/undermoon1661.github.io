---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<!-- TODO: CV PDF를 files/cv.pdf 로 추가한 뒤 아래 줄의 주석을 해제하세요. -->
<!-- [Download CV (PDF)]({{ base_path }}/files/cv.pdf) -->

Education
======
* **M.S. student**, Department of AI Convergence Security, Soongsil University, Sep. 2026 – Present
  * Advisor: Prof. Jinhong Jung (Data Mining Lab)
* **Bachelor's degree**, School of Software, Soongsil University, 2026

Research Interests
======
* LLM Privacy
* PII Protection
* Privacy-Preserving NLP

<!-- TODO: 경력(Experience), 기술(Skills), 수상(Awards) 등이 생기면 위와 같은 형식으로 섹션을 추가하세요. -->

Publications
======
{% if site.publications.size > 0 %}
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
{% else %}
* Coming soon.
{% endif %}
