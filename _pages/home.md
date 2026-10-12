---
title: "Junbo Qi"
layout: homelay
permalink: /
---
<div markdown="0">
<section class="hero" aria-labelledby="hero-name">
  <div class="hero-heading"><h1 id="hero-name">Junbo Qi<span class="chinese-name" lang="zh-CN">戚俊博</span></h1></div>
  <p class="hero-focus">Foundation Models <span>·</span> Web Coding <span>·</span> 3D</p>
  <div class="hero-bottom">
    <p class="hero-bio">Multimodal Intelligence Team, <strong>StepFun</strong>. Building foundation-model capabilities for Web Coding, with a focus on 3D.</p>
    <div class="profile-links" aria-label="Profile links">
      {% for member in site.data.pi %}
      {% if member.email %}<a href="mailto:{{ member.email }}">Email <span aria-hidden="true">↗</span></a>{% endif %}
      {% if member.github %}<a href="{{ member.github }}" target="_blank" rel="noopener noreferrer">GitHub <span aria-hidden="true">↗</span></a>{% endif %}
      {% if member.dblp %}<a href="{{ member.dblp }}" target="_blank" rel="noopener noreferrer">DBLP <span aria-hidden="true">↗</span></a>{% endif %}
      {% if member.scholar %}<a href="{{ member.scholar }}" target="_blank" rel="noopener noreferrer">Scholar <span aria-hidden="true">↗</span></a>{% endif %}
      {% if member.cv %}<a href="{{ member.cv | relative_url }}">CV <span aria-hidden="true">↗</span></a>{% endif %}
      {% if member.researchgate %}<a href="{{ member.researchgate }}" target="_blank" rel="noopener noreferrer">ResearchGate <span aria-hidden="true">↗</span></a>{% endif %}
      {% endfor %}
    </div>
  </div>
</section>
<section class="section research-section" id="research" aria-labelledby="research-title">
  <div class="section-heading"><div><span class="section-number">01 /</span><h2 id="research-title">Research</h2></div></div>
  {% bibliography %}
</section>
<section class="section" id="experience" aria-labelledby="experience-title">
  <div class="section-heading"><div><span class="section-number">02 /</span><h2 id="experience-title">Experience</h2></div></div>
  <div class="experience-row"><h3>StepFun <span lang="zh-CN">阶跃星辰</span></h3><div><p>Multimodal Intelligence Team</p><span>Foundation models · Web Coding · 3D</span></div><span class="current-label">Current</span></div>
  <div class="experience-row"><h3>JD.com</h3><div><p>Model Department</p><span>Generative recommendation</span></div></div>
  <div class="experience-row"><h3>X-Humanoid</h3><div><p>WFM System Team</p><span>Embodied VLM post-training</span></div></div>
  <div class="experience-row"><h3>Codesk Inc.</h3><div><p>AI Application</p><span>AIGC &amp; agents</span></div></div>
</section>
<section class="section education-section" id="education" aria-labelledby="education-title">
  <div class="section-heading"><div><span class="section-number">03 /</span><h2 id="education-title">Education</h2></div></div>
  <div class="education-row"><div><h3>Waseda University</h3><p>M.Eng. in Information, Production and Systems</p><p class="education-note">MEXT Scholar · Advised by Prof. Osamu Yoshie</p></div><span class="date">2024 — 2026</span></div>
  <div class="education-row"><div><h3>Southeast University</h3><p>B.Eng. in Traffic Engineering · School of Transportation</p></div><span class="date">2021 — 2025</span></div>
</section>
</div>
