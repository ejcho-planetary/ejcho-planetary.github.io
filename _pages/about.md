---
layout: academic
permalink: /
---
<header class="home-intro">
  <div class="intro-copy">
    <h1>{{ site.author.name | escape }}</h1>
    <p class="intro-position">{{ site.author.bio | escape }}<br>{{ site.author.employer | escape }}</p>
    <p class="intro-description">I study space weathering and water on the Moon, with a focus on spectroscopy. My work combines analysis of remote sensing data with laboratory measurements.</p>
    <a class="academic-link" href="{{ site.author.orcid | escape }}">ORCID <span aria-hidden="true">↗</span></a>
  </div>
  {% if site.author.avatar %}
    <img class="intro-avatar" src="{{ site.author.avatar | prepend: '/images/' | relative_url }}" alt="{{ site.author.name | escape }}">
  {% endif %}
</header>

<section aria-labelledby="interests">
  <div class="section-heading"><h2 id="interests">Research interests</h2><a class="academic-link" href="{{ '/research/' | relative_url }}">Explore research <span aria-hidden="true">→</span></a></div>
  <ul class="interest-list">
    <li><a href="{{ '/research/#lunar-spectroscopy' | relative_url }}">Lunar spectroscopy and polarimetry</a></li>
    <li><a href="{{ '/research/#space-weathering' | relative_url }}">Space weathering and lunar volatiles</a></li>
    <li><a href="{{ '/research/#planetary-surfaces' | relative_url }}">Planetary surface evolution</a></li>
  </ul>
</section>

<section aria-labelledby="publications">
  <div class="section-heading"><h2 id="publications">Publications</h2><a class="academic-link" href="{{ '/publications/' | relative_url }}">Publications by year <span aria-hidden="true">→</span></a></div>
  {% assign publications = site.publications | sort: "sort_date" | reverse %}
  {% for item in publications %}
    {% include academic-record.html item=item %}
  {% endfor %}
</section>

<section aria-labelledby="news">
  <div class="section-heading"><h2 id="news">Recent news</h2></div>
  {% assign recent_paper = site.publications | where: "publication_key", "lunar-simulants" | first %}
  <ul class="news-list">
    {% if recent_paper %}<li><time datetime="2026-10">Oct 2026</time><span>Published a study of grain size and metallic iron in lunar simulants in <a href="{{ recent_paper.url | relative_url }}"><em>JGR: Planets</em></a>.</span></li>{% endif %}
  </ul>
</section>
