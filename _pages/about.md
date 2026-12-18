---
permalink: /
title: "Yulin Hu"
excerpt: "Yulin Hu, master's student and incoming Ph.D. student (Spring 2027) at Harbin Institute of Technology. Research on long-term agent memory, personalization, and safe language models."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---
<h1 id="about">Yulin Hu</h1>

Hello! I am a master's student in Computer Science and Technology at [Harbin Institute of Technology](https://www.hit.edu.cn/), in the **Sentiment Computing (SC) group** of [SCIR](https://ir.hit.edu.cn/) (Research Center for Social Computing and Interactive Robotics). I have been admitted to HIT's Ph.D. program and will begin my doctoral studies in **Spring 2027**. I am advised by [Prof. Yanyan Zhao](https://homepage.hit.edu.cn/yanyan?lang=zh) and co-advised by [Prof. Weixiang Zhao](https://circle-hit.github.io/). I am currently a research intern at **Huawei Consumer Business Group**.

My research focuses on **long-term memory for multimodal agents**: how agents store, maintain, retrieve, and use information across sustained interactions. I also work on **personalized and empathetic dialogue**, **safety alignment**, and **reasoning in large language models**.

I am interested in building agents that understand users over time and use memory when it is relevant and helpful. Feel free to reach out at [ylhu@ir.hit.edu.cn](mailto:ylhu@ir.hit.edu.cn).

<h2 id="news">🔥 News</h2>

- **Dec. 2026** · [How Do Language Models Use Memory?](https://openreview.net/forum?id=4DnDvAwDsJ) and [Concord](https://openreview.net/forum?id=5EqmkQN9bK) were accepted to **ICLR 2027**.

- **Dec. 2026** · [LENS](https://arxiv.org/abs/2410.04407), our work on multilingual enhancement for large language models, was accepted to **AAAI 2027**.

- **Nov. 2026** · Admitted to the Ph.D. program at **Harbin Institute of Technology** through the master's-to-Ph.D. transfer pathway. I will begin my doctoral studies in **Spring 2027**.

- **Oct. 2026** · [SC-Embedding](https://github.com/yulinlp/SC-Embedding) is under review at **WWW 2027**. Code is available.

- **Sept. 2026** · [CUE-Mem](https://arxiv.org/abs/2609.32574), our benchmark for long-term user memory from implicit multimodal cues, is now available on arXiv. Under review at **AAAI 2027**.

- **2026** · [OP-Bench](https://arxiv.org/abs/2601.13722), our work on over-personalization in memory-augmented conversational agents, is accepted to **EMNLP 2026**.
- **2026** · Our work on proactive memory retrieval, tool-enhanced emotional support, and personalized-agent safety appears at **ACL 2026 / Findings**.
- **2025** · I started my master's studies at Harbin Institute of Technology.

<div class="publications-heading" id="publications">
<h2>📝 Publications</h2>
<div class="citation-stat" aria-label="{{ site.data.scholar_metrics.total_citations }} total citations"><strong>{{ site.data.scholar_metrics.total_citations }}</strong><span>Citations</span></div>
</div>

<nav class="topic-index" aria-label="Publication topics">
{% for group in site.data.publications %}<a href="#{{ group.id }}">{{ group.icon }} {{ group.name }}</a>{% endfor %}
</nav>

{% for group in site.data.publications %}
<section class="publication-topic" aria-labelledby="{{ group.id }}">
<h3 id="{{ group.id }}">{{ group.icon }} {{ group.name }}</h3>
<ul class="publication-list">
{% for paper in group.papers %}
<li class="publication-entry">
{% if paper.distinction != empty %}<span aria-hidden="true">🏆</span> {% elsif paper.featured_citations %}<span aria-hidden="true">🔥</span> {% endif %}<span class="{{ paper.venue_type }}-tag">{{ paper.venue | escape }}</span>
{% if paper.distinction != empty %}<a class="paper-distinction" href="{{ paper.distinction_source | escape }}">({{ paper.distinction | escape }})</a>{% endif %}
{% if paper.submission_status %}<span class="submission-status">({{ paper.submission_status | escape }})</span>{% endif %}
<a class="paper-title" href="{{ paper.paper_url | escape }}">{{ paper.title | escape }}</a>{% if paper.authors != empty %},
<span class="paper-authors">{% assign author_names = paper.authors | split: ', ' %}{% assign before_yulin = true %}{% for author_name in author_names %}{% if author_name == 'Yulin Hu' %}<strong>{{ author_name | escape }}{% if paper.co_first_author %}<sup title="Co-first author">*</sup>{% endif %}</strong>{% assign before_yulin = false %}{% else %}{{ author_name | escape }}{% if paper.co_first_author and before_yulin %}<sup title="Co-first author">*</sup>{% endif %}{% endif %}{% unless forloop.last %}, {% endunless %}{% endfor %}.</span>{% endif %}
{% if paper.co_first_author %}<span class="student-first-tag">Co-first Author</span> {% elsif paper.first_author %}<span class="student-first-tag">First Author</span> {% elsif paper.student_first_author %}<span class="student-first-tag">Student First Author</span> {% endif %}
{% for tag in paper.tags %}<span class="topic-tag tag-{{ tag.style }}">{{ tag.label }}</span> {% endfor %}
{% for link in paper.links %}{% unless link.label == 'Paper' %}<a class="paper-resource" href="{{ link.url | escape }}">[{{ link.label }}]</a> {% endunless %}{% endfor %}
{% if paper.citations and paper.citations > 0 %}<a class="citation-count{% if paper.featured_citations %} citation-highlight{% endif %}" href="{{ paper.scholar_url | escape }}" title="Google Scholar citations, checked {{ paper.citation_checked }}">{% if paper.featured_citations %}🔥 {% endif %}Citations: {{ paper.citations }}</a>{% endif %}
</li>
{% endfor %}
</ul>
</section>
{% endfor %}

<h2 id="projects">🛠️ Research & Applications</h2>

- **[QiaoBan](https://github.com/HIT-SCIR-SC/QiaoBan)** — Core developer of a personalized, empathetic conversational model for children and adolescents. [Official news: QiaoBan-P1 release](https://ir.hit.edu.cn/2025/0626/c19589a372759/page.htm) (June 2025).
- **HIT AI Counselor** — Core project lead and developer of a campus assistant combining university knowledge retrieval and empathetic dialogue. [Project news: official launch](https://ir.hit.edu.cn/2025/0806/c19589a376151/page.htm) (August 2025).

<h2 id="education">🎓 Education</h2>

- **Spring 2027 (incoming)** · Ph.D. studies, **Harbin Institute of Technology**. Admitted through the master's-to-Ph.D. transfer pathway.
- **Sept. 2025 – Present** · Master's student in Computer Science and Technology, **Harbin Institute of Technology**. Advisor: Prof. Yanyan Zhao; Co-advisor: [Prof. Weixiang Zhao](https://circle-hit.github.io/).
- **Sept. 2021 – June 2025** · Bachelor’s degree in Computer Science and Technology, School of Future Technology, **Harbin Institute of Technology**.

<h2 id="experience">💻 Research Internships</h2>

- **Huawei Consumer Business Group** · Research Intern · **June 2026 – Present**.
- **Du Xiaoman Financial Technology** · Research Intern · **Dec. 2024 – Mar. 2025**. Research on empathetic and role-based conversational language models.

<h2 id="honors">🎖️ Honors & Awards</h2>

- **National Scholarship for Graduate Students**, Harbin Institute of Technology, 2026.
- **University-level Outstanding Student Role Model**, Harbin Institute of Technology, 2026.
- **Special-class Graduate Academic Scholarship**, Harbin Institute of Technology, 2025 & 2026.
- **Outstanding Undergraduate Thesis**, Harbin Institute of Technology, 2025.
- **Wentian Scholarship** (college-level), Harbin Institute of Technology, **four consecutive years**.
- **Innovation and Entrepreneurship Scholarship** (college-level), Harbin Institute of Technology, **four consecutive years**.

<h2 id="service">🤝 Academic Service</h2>

- **Journal Reviewer:** Science China Information Sciences (SCIS).
- **Conference Reviewer:** ICLR 2027, WWW 2027.

<footer class="site-credit">Last updated: December 2026 · Built with <a href="https://github.com/RayeRen/acad-homepage.github.io">AcadHomepage</a>, following <a href="https://lightchen233.github.io/">Qiguang Chen's homepage</a>.
<div class="site-traffic" aria-live="polite"><span id="busuanzi_container_site_pv" style="display: none;">Page views: <span id="busuanzi_value_site_pv"></span></span></div>
</footer>
