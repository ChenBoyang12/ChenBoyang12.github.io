---
permalink: /
title: "About me"
excerpt: "Boyang Chen (陈博洋) studies quantum cryptography and quantum algorithms at Tsinghua University."
author_profile: true
selected_papers:
  - "2609.32603" # One-time memory
  - "2510.07859" # Minimal quantum cryptography
  - "2404.03295" # Single Haar random state
  - "2411.03255" # Error interference
  - "2608.06094" # Time-dependent Hamiltonian simulation
redirect_from:
  - /about/
  - /about.html
---

I'm Boyang Chen (陈博洋), a third-year Ph.D. student in the Department of Computer Science and Technology at Tsinghua University. My advisor is Zhengfeng Ji, and my co-advisor is Andrea Coladangelo at the University of Washington. I received my bachelor's degree from Tsinghua's Institute for Interdisciplinary Information Sciences.

I work on **quantum cryptography** and **quantum algorithms**. My research asks what assumptions are needed for secure quantum protocols and how efficiently quantum computers can simulate physical systems.

**Email** &nbsp; boyangchen12 [at] gmail [dot] com

## Selected papers

{% for arxiv_id in page.selected_papers %}
  {% assign paper = site.publications | where: "arxiv", arxiv_id | first %}
  {% if paper %}
  {% include publication.html paper=paper view="home" %}
  {% endif %}
{% endfor %}

<a class="publication-index" href="{{ '/publications/' | relative_url }}">All publications and preprints</a>
