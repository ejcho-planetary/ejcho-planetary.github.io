---
layout: academic
title: CV
permalink: /cv/
redirect_from:
  - /resume
---
<section aria-labelledby="appointments">
  <div class="section-heading"><h2 id="appointments">Appointments</h2></div>
  <dl class="cv-list">
    <div><dt>Nov 2024–present</dt><dd><strong>Postdoctoral Researcher</strong><br>Korea Astronomy and Space Science Institute</dd></div>
    <div><dt>Sep 2023–Oct 2024</dt><dd><strong>Postdoctoral Researcher</strong><br>Chungnam National University</dd></div>
  </dl>
</section>

<section aria-labelledby="education">
  <div class="section-heading"><h2 id="education">Education</h2></div>
  <dl class="cv-list">
    <div><dt>2017–2023</dt><dd><strong>Ph.D., Astronomy and Space Science</strong><br>University of Science and Technology, Korea</dd></div>
    <div><dt>2015–2017</dt><dd><strong>M.S., Astronomy, Space Science and Geology</strong><br>Chungnam National University</dd></div>
    <div><dt>2011–2015</dt><dd><strong>Bachelor’s degree, Astronomy and Space Science</strong><br>Chungnam National University</dd></div>
  </dl>
</section>

<section aria-labelledby="research-funding">
  <div class="section-heading"><h2 id="research-funding">Research Funding</h2></div>
  <dl class="cv-list">
    <div>
      <dt>Awarded Sep 2023</dt>
      <dd><strong>Principal Investigator</strong><br>
      <em>Enhancing Lunar Spectroscopic Analyses through Spectral and Polarization Examination of Apollo Samples and Lunar Polarization Data</em><br>
      National Research Foundation of Korea, funded by the Ministry of Education<br>
      <span class="record-meta">Administrative closure: Oct 2025</span></dd>
    </div>
  </dl>
</section>

<section aria-labelledby="research-experience">
  <div class="section-heading"><h2 id="research-experience">Research Experience</h2></div>
  <p><strong>Apollo 16 lunar soil sample loan</strong><br>
  Secured a lunar soil sample loan from NASA Johnson Space Center as principal investigator.</p>
</section>

<section aria-labelledby="cv-publications">
  <div class="section-heading"><h2 id="cv-publications">Publications</h2><a class="academic-link" href="{{ '/publications/' | relative_url }}">Publications by year <span aria-hidden="true">→</span></a></div>
  {% assign publications = site.publications | sort: "sort_date" | reverse %}
  {% for item in publications %}{% include academic-record.html item=item %}{% endfor %}
</section>

<section aria-labelledby="cv-presentations">
  <div class="section-heading"><h2 id="cv-presentations">Recent presentations</h2><a class="academic-link" href="{{ '/talks/' | relative_url }}">All presentations <span aria-hidden="true">→</span></a></div>
  {% assign recent = site.talks | sort: "sort_date" | reverse %}
  {% for item in recent limit:3 %}{% include academic-record.html item=item %}{% endfor %}
</section>
