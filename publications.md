---
layout: default
title: Publications
permalink: /publications/
---
{% assign years = site.data.publications | group_by: 'year' %}
<section class="section pubs-page">
<h1>Publications</h1>
<p class="muted">Also on <a href="https://arxiv.org/a/vavilov_m_1">arXiv</a> and <a href="https://orcid.org/0000-0002-4953-8069">ORCID</a>.</p>
{% for y in years %}
<div class="year">
<h2 id="y{{ y.name }}">{{ y.name }}</h2>
<ol class="cites">
{% for p in y.items %}<li><span class="t">{{ p.title }}</span> <span class="a">{{ p.authors }}.</span> <span class="v">{% if p.journal and p.journal != '' %}{% if p.doi and p.doi != '' %}<a href="https://doi.org/{{ p.doi }}">{{ p.journal }}</a>{% else %}{{ p.journal }}{% endif %}{% else %}Preprint{% endif %}{% if p.arxiv and p.arxiv != '' %} · <a href="https://arxiv.org/abs/{{ p.arxiv }}">arXiv:{{ p.arxiv }}</a>{% endif %}</span></li>
{% endfor %}</ol>
</div>
{% endfor %}
</section>
