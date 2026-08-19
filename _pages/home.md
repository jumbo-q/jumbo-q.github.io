---
title: "Junbo Qi"
layout: homelay
sitemap: false
permalink: /
# banner_image: /images/your-banner.jpg  # add your banner image to /images and uncomment this line
---

<div class="hero">
{% for member in site.data.pi %}
{% if member.photo %}
<img class="hero-photo" src="{{ "/images/" | append: member.photo | relative_url }}" alt="{{ member.name }}"/>
{% endif %}
<h1 class="hero-name">{{ member.name }}</h1>
<p class="hero-role">{{ member.info }}</p>
<div class="hero-links">
{% if member.email %}<a href="mailto:{{ member.email }}" target="_blank" title="Email"><i class="fa fa-envelope"></i></a>{% endif %}{% if member.dblp %}<a href="{{ member.dblp }}" target="_blank" title="DBLP"><i class="ai ai-dblp"></i></a>{% endif %}{% if member.scholar %}<a href="{{ member.scholar }}" target="_blank" title="Google Scholar"><i class="ai ai-google-scholar"></i></a>{% endif %}{% if member.github %}<a href="{{ member.github }}" target="_blank" title="GitHub"><i class="fa fa-github"></i></a>{% endif %}{% if member.researchgate %}<a href="{{ member.researchgate }}" target="_blank" title="ResearchGate"><i class="ai ai-researchgate"></i></a>{% endif %}{% if member.cv %}<a href="{{ member.cv | relative_url }}" target="_blank" title="CV"><i class="ai ai-cv"></i></a>{% endif %}
</div>
{% if member.educationshort %}<p class="hero-education">{{ member.educationshort | join: " &middot; " }}</p>{% endif %}
{% endfor %}
</div>

<div class="home-intro" markdown="1">

Multimodal Intelligence Team, StepFun. Working on foundation models.

M.Eng. student (MEXT Scholar), Waseda University, advised by Prof. Osamu Yoshie.

Interests: multi-modal LLM post-training, generative recommendation, embodied agents.

</div>

{% if page.banner_image %}
<div class="container">
<div class="row">
<center>
<img src="{{ page.banner_image | relative_url }}" width="100%" style="opacity: 0.9;"/><br/>
  <br/>
</center>
</div>
</div>
<br/>
{% endif %}

<h3 class="section-title"><span>Experience</span></h3>

<ul class="experience-list">
  <li><span class="exp-org">StepFun</span><span class="exp-detail">&mdash; Multimodal Intelligence Team, foundation models</span></li>
  <li><span class="exp-org">JD.com</span><span class="exp-detail">&mdash; Model Department, generative recommendation</span></li>
  <li><span class="exp-org">X-Humanoid</span><span class="exp-detail">&mdash; WFM System Team, embodied VLM post-training</span></li>
  <li><span class="exp-org">Codesk Inc.</span><span class="exp-detail">&mdash; AI Application, AIGC / agents</span></li>
</ul>

<h3 class="section-title"><span>Publications</span></h3>

{% bibliography %}
