---
layout: default
---
{% assign news = site.data.news.recent_news | sort: 'date' | reverse %}
<section class="section intro">
<img src="{{ site.baseurl }}/images/maxim.jpg" alt="Maxim G. Vavilov" width="416" height="416">
<div>
<h1>Maxim G. Vavilov</h1>
<p class="role">Professor of Physics, University of Wisconsin–Madison</p>
<p>Research focused on the fundamental physics of superconducting quantum circuits, with emphasis on fluxonium qubits, Josephson junction dynamics, and circuit quantum electrodynamics. Work bridges condensed matter theory and quantum information science, exploring decoherence mechanisms, many-body quantum systems, and quantum thermodynamics.</p>
<ul class="links">
<li><a href="mailto:vavilov@wisc.edu">vavilov@wisc.edu</a></li>
<li><a href="https://arxiv.org/search/?query=Maxim+G+Vavilov&amp;searchtype=author">arXiv</a></li>
<li><a href="https://orcid.org/0000-0002-4953-8069">ORCID</a></li>
</ul>
</div>
</section>

<section class="section" id="news">
<h2>News</h2>
<ol class="news">
{% for item in news limit: 5 %}{% include news-item.html item=item %}{% endfor %}
</ol>
{% if news.size > 5 %}
<details class="more">
<summary>Earlier news</summary>
<ol class="news">
{% for item in news offset: 5 %}{% include news-item.html item=item %}{% endfor %}
</ol>
</details>
{% endif %}
</section>

<section class="section" id="research">
<h2>Research</h2>
<p>Our research focuses on the theoretical foundations of quantum computing, with particular emphasis on superconducting quantum circuits and their applications. We combine analytical methods with numerical simulations to understand and optimize quantum gate operations, decoherence processes, and error correction.</p>
<div class="cols">
<div>
<h3>Theoretical methods</h3>
<ul>
<li>Circuit quantization and Hamiltonian analysis</li>
<li>Master equation approaches for open quantum systems</li>
<li>Perturbation theory and effective Hamiltonian methods</li>
<li>Numerical diagonalization and time evolution</li>
</ul>
</div>
<div>
<h3>Current projects</h3>
<ul>
<li>Fluxonium qubit systems, 2-qbt gates, and scaling up fluxonium systems</li>
<li>Quantum error correction of superconducting qubits</li>
<li>Novel solid-state-based qubit theory</li>
</ul>
</div>
</div>
<div class="areas">
{% for area_id in site.data.research_areas_index.areas %}{% assign area = site.data.research_areas[area_id] %}{% if area %}
<div>
{% assign icon = site.static_files | where: 'path', area.icon | first %}<div class="area-head">{% if icon %}<span class="area-icon" aria-hidden="true">{% assign icon_rel = area.icon | remove_first: '/' %}{% include_relative {{ icon_rel }} %}</span>{% endif %}<h3>{{ area.title }}</h3></div>
<ol class="cites">
{% for paper in area.selected_papers %}<li><span class="t">{{ paper.title }}</span> <span class="a">{{ paper.authors }}.</span> <span class="v">{% if paper.url %}<a href="{{ paper.url }}">{{ paper.journal }}</a>{% else %}{{ paper.journal }}{% endif %} ({{ paper.year }})</span></li>
{% endfor %}
</ol>
</div>
{% endif %}{% endfor %}
</div>
</section>

<section class="section" id="collaborations">
<h2>Collaborations and service</h2>
<div class="cols">
<div>
<h3>Collaborators</h3>
<ul>
<li>Vladimir E. Manucharyan (EPFL): fluxonium qubits</li>
<li>Chen Wang (University of Massachusetts Amherst): circuit QED</li>
<li>Javad Shabani (New York University): hybrid superconducting devices</li>
</ul>
</div>
<div>
<h3>At UW–Madison</h3>
<ul>
<li>Robert McDermott: superconducting circuits</li>
<li>Alex Levchenko: superconductivity and Josephson junctions</li>
<li>Robert Joynt: noise and decoherence in qubits</li>
<li>Ilya Esterlis: electromagnetic noise from superconductors</li>
</ul>
</div>
<div>
<h3>Industry advisory</h3>
<p>Scientific Advisor at <a href="https://seeqc.com/">SEEQC</a>, a quantum computing company developing scalable digital quantum management systems and system-on-chip solutions for practical quantum computing.</p>
</div>
</div>
</section>

<section class="section" id="group">
<h2>Group</h2>
<ul class="people">
{% for entry in site.data.members %}{% assign m = entry[1] %}{% assign pos = m.position | strip %}{% assign posd = pos | downcase %}{% if pos != '' %}{% unless posd contains 'former' %}
<li>
<img src="{{ site.baseurl }}/members/{{ m.image | default: 'default.jpg' }}" alt="{{ m.name }}" width="120" height="120">
<div class="name">{{ m.name }}</div>
<div class="pos">{{ pos }}</div>
{% if m.bio %}<p class="bio">{{ m.bio }}</p>{% endif %}
<ul class="links">
{% if m.personal_website and m.personal_website != '' %}<li><a href="{{ m.personal_website }}">Website</a></li>{% endif %}
{% if m.social_media.github and m.social_media.github != '' %}<li><a href="{{ m.social_media.github }}">GitHub</a></li>{% endif %}
{% if m.social_media.linkedin and m.social_media.linkedin != '' %}<li><a href="{{ m.social_media.linkedin }}">LinkedIn</a></li>{% endif %}
{% if m.social_media.twitter and m.social_media.twitter != '' %}<li><a href="{{ m.social_media.twitter }}">X</a></li>{% endif %}
{% if m.email and m.email != '' %}{% assign e = m.email | replace: ' at ', '@' %}{% unless e contains '@' %}{% assign e = e | replace: 'atwisc.edu', '@wisc.edu' %}{% endunless %}<li><a href="mailto:{{ e }}">Email</a></li>{% endif %}
</ul>
</li>
{% endunless %}{% endif %}{% endfor %}
</ul>

<div class="alumni cols">
<div>
<h3>PhD alumni</h3>
<ul>{% for a in site.data.alumni.phd_alumni %}<li>{{ a.name }} <span class="pos">· {{ a.position }}</span></li>{% endfor %}</ul>
</div>
<div>
<h3>Postdoctoral alumni</h3>
<ul>{% for a in site.data.alumni.postdoc_alumni %}<li>{{ a.name }} <span class="pos">· {{ a.position }}</span></li>{% endfor %}</ul>
</div>
<div>
<h3>Master's and undergraduate alumni</h3>
<ul>{% for a in site.data.alumni.masters_undergrad_alumni %}<li>{{ a.name }} <span class="pos">({{ a.type }}) · {{ a.position }}</span></li>{% endfor %}</ul>
</div>
</div>
</section>

<section class="section" id="join">
<h2>Join the group</h2>
<p>We welcome inquiries from prospective graduate students and postdoctoral researchers interested in theoretical condensed matter physics and quantum computing.</p>
<div class="cols">
<div>
<h3>Graduate students (Ph.D.)</h3>
<p>We welcome applications from prospective Ph.D. students. Ideal candidates have:</p>
<ul>
<li>Strong foundation in quantum mechanics and statistical physics</li>
<li>Programming skills (Python, Mathematica, or similar)</li>
<li>Interest in theoretical physics and quantum information</li>
</ul>
<p>Apply through <a href="https://www.physics.wisc.edu/">UW–Madison Physics</a>.</p>
</div>
<div>
<h3>Postdoctoral researchers</h3>
<p>Opportunities for postdocs with expertise in:</p>
<ul>
<li>Superconducting quantum circuits and circuit QED</li>
<li>Quantum information theory and quantum computing</li>
<li>Condensed matter theory</li>
</ul>
<p>Send CV and research statement to <a href="mailto:vavilov@wisc.edu">vavilov@wisc.edu</a>.</p>
</div>
<div>
<h3>Undergraduate researchers</h3>
<p>UW–Madison undergraduates interested in quantum computing research are encouraged to reach out to me or current phd students.</p>
</div>
</div>
</section>
