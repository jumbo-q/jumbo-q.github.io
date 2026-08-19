---
title: "Publications"
layout: gridlay
sitemap: false
permalink: /publications/
---

## Publications

<div class="jumbotron">
Selected publications and preprints on multi-modal LLM post-training, generative recommendation, and embodied intelligence. Role tags next to my name (e.g. <b>First Author</b>) indicate my contribution.
</div>

{% bibliography --query @*[keywords ^= main] %}

### Other Works

{% bibliography --query @*[keywords != main] %}
