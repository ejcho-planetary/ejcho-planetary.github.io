---
layout: academic
title: Sitemap
permalink: /sitemap/
---
<ul>
{% for link in site.data.navigation.main %}
  <li><a href="{{ link.url | relative_url }}">{{ link.title }}</a></li>
{% endfor %}
</ul>
<p><a href="{{ '/sitemap.xml' | relative_url }}">XML sitemap</a></p>
