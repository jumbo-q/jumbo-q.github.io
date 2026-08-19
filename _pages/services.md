---
title: "Experience"
layout: gridlay
sitemap: false
permalink: /services/
---

## Experience

<div class="jumbotron">
<p>
  Internship experience across foundation-model post-training, industrial recommendation, embodied intelligence, and AIGC applications.
</p>
{% for group in site.data.academic_services %}
<h4>{{ group.section }}</h4>
<ul>
  {% for item in group.items %}
    <li>{{ item }}</li>
  {% endfor %}
</ul>
{% endfor %}
</div>
