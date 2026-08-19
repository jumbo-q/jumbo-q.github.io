---
title: "About"
layout: gridlay
sitemap: false
permalink: /about/
---

## About Me

{% for member in site.data.pi %}

<div class="jumbotron">
<div class="row">
<div class="col-sm-3">
  <img src="{{ "/images/" | append: member.photo | relative_url }}" width="100%" style="max-width:250px"/>
</div>
<div class="col-sm-9 col-xs-12" style="top: 10px">
  
  <h3>{{ member.name }}</h3>
  
  <h5><i>{{ member.info }}</i></h5>
  {% if member.email %}<a href="mailto:{{ member.email }}" target="_blank"><i class="fa fa-envelope-square fa-3x"></i></a> {% endif %}
  {% if member.cv %} <a href="{{ member.cv | relative_url }}" target="_blank"><i class="ai ai-cv-square ai-3x"></i></a> {% endif %}
  {% if member.scholar %} <a href="{{ member.scholar }}" target="_blank"><i class="ai ai-google-scholar-square ai-3x"></i></a> {% endif %}
  {% if member.github %} <a href="{{ member.github }}" target="_blank"><i class="fa fa-github-square fa-3x"></i></a> {% endif %}
  {% if member.researchgate %} <a href="{{ member.researchgate }}" target="_blank"><i class="ai ai-researchgate-square ai-3x"></i></a> {% endif %}

  <p>
    I am an M.Eng. student (MEXT Scholar) at the <b>Graduate School of Information, Production and Systems, Waseda University</b>, advised by Prof. Osamu Yoshie. My work focuses on the post-training of multi-modal large language models — RLHF/RLVR, preference optimization, and agentic reasoning — and on how these techniques transfer to generative recommendation, information retrieval, and embodied/GUI agents.
  </p>

  <p>
    Before Waseda, I completed my B.Eng. in Traffic Engineering at Southeast University. Since then I have worked as an algorithm intern at StepFun (阶跃星辰), JD.com, X-Humanoid, and Codesk Inc., shipping generative recommendation models and preference-optimization algorithms to production at scale, and contributing to several embodied-AI and multi-modal research projects. See <a href="{{ "/services/" | relative_url }}">Experience</a> for details.
  </p>

  <ul style="overflow: hidden">
    {% for education in member.education %}
      <li>{{ education | replace: "-","&#8211;" }}</li>
    {% endfor %}
  </ul>

</div>
</div>
</div>
{% endfor %}

<div class="jumbotron">
  <h3>Research Interests</h3>
  <ul>
    <li>Post-training of multi-modal large language models (RLHF, RLVR, preference optimization).</li>
    <li>Generative recommendation systems and industrial-scale ranking/retrieval.</li>
    <li>Embodied intelligence, spatial reasoning, and GUI agents.</li>
    <li>Reliable, reproducible reward modeling for reinforcement learning with noisy feedback.</li>
  </ul>
</div>

{% if site.data.awards %}

<div class="jumbotron">
  <h3>Awards & Honors</h3>
  <ul>
    {% for award in site.data.awards %}
      <li>{{ award.name | replace: "-","&#8211;" }}</li>
    {% endfor %}
  </ul>
</div>
{% endif %}
