---
title: "Blog"
layout: page
sitemap: false
permalink: /blogs/
---

Notes on research, engineering, and things I learn along the way.

<ul>
  {% for post in site.posts %}
    <li>
      {{ post.date | date_to_string }}: <a href="{{ post.url | relative_url }}">{{ post.title}}</a>
    </li>
  {% endfor %}
</ul>
