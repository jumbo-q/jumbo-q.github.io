---
title: "Junbo Qi"
layout: homelay
permalink: /
---
<div markdown="0">
<section class="hero" aria-labelledby="hero-name">
  <div class="hero-heading"><h1 id="hero-name">Junbo Qi<span class="chinese-name" lang="zh-CN">戚俊博</span></h1><p class="aliases">{% for member in site.data.pi %}{{ member.aliases | join: " / " }}{% endfor %}</p></div>
  <p class="hero-focus">Foundation Models <span>·</span> Web Coding <span>·</span> 3D</p>
  <div class="hero-bottom">
    <p class="hero-bio">Multimodal Intelligence Team, <strong>StepFun</strong>. Building foundation-model capabilities for Web Coding, with a focus on 3D.</p>
  </div>
</section>
<section class="section contact-section" id="contact" aria-labelledby="contact-title">
  <div class="contact-columns">
    <div>
      <h2 id="contact-title">Contact</h2>
      <dl class="contact-list">
        <div><dt>Email</dt><dd><a href="mailto:{{ site.email }}">{{ site.email }}</a></dd></div>
        {% for member in site.data.pi %}{% if member.wechat %}<div><dt>WeChat <span lang="zh-CN">微信</span></dt><dd class="wechat-id">{{ member.wechat }}</dd></div>{% endif %}{% endfor %}
      </dl>
    <div class="profile-links" aria-label="Profile links">
      {% for member in site.data.pi %}
      {% if member.github %}<a href="{{ member.github }}" target="_blank" rel="noopener noreferrer">GitHub <span aria-hidden="true">↗</span></a>{% endif %}
      {% if member.dblp %}<a href="{{ member.dblp }}" target="_blank" rel="noopener noreferrer">DBLP <span aria-hidden="true">↗</span></a>{% endif %}
      {% if member.scholar %}<a href="{{ member.scholar }}" target="_blank" rel="noopener noreferrer">Scholar <span aria-hidden="true">↗</span></a>{% endif %}
      {% if member.cv %}<a href="{{ member.cv | relative_url }}">CV <span aria-hidden="true">↗</span></a>{% endif %}
      {% if member.researchgate %}<a href="{{ member.researchgate }}" target="_blank" rel="noopener noreferrer">ResearchGate <span aria-hidden="true">↗</span></a>{% endif %}
      {% endfor %}
    </div>
    </div>
    <div class="social-media" id="social" aria-labelledby="social-title">
      <h2 id="social-title">Social Media</h2>
      <div class="social-links">
        {% for member in site.data.pi %}
        <a href="{{ member.bilibili }}" target="_blank" rel="noopener noreferrer">Bilibili <span aria-hidden="true">↗</span></a>
        <a href="{{ member.youtube }}" target="_blank" rel="noopener noreferrer">YouTube <span aria-hidden="true">↗</span></a>
        {% endfor %}
      </div>
    </div>
  </div>
</section>
<section class="section" id="experience" aria-labelledby="experience-title">
  <div class="section-heading"><div><span class="section-number">01 /</span><h2 id="experience-title">Work Experience</h2></div></div>
  <div class="work-company"><h3>StepFun <span lang="zh-CN">阶跃星辰</span></h3><p>Multimodal Intelligence Team · Foundation Models</p></div>
  <div class="career-row">
    <div><h4>Full-time <span class="employment-type">FTE</span></h4><p>Web Coding · Focus on 3D</p></div>
    <span class="date"><time datetime="2026-09">2026.09</time> — Present</span>
  </div>
  <div class="career-row">
    <div><h4>Pre-employment Intern <span class="employment-type" lang="zh-CN">校招提前实习</span></h4><p>GUI Agents for foundation models</p></div>
    <span class="date"><time datetime="2026-04">2026.04</time> — <time datetime="2026-09">2026.09</time></span>
  </div>
</section>
<section class="section education-section" id="education" aria-labelledby="education-title">
  <div class="section-heading"><div><span class="section-number">02 /</span><h2 id="education-title">Education</h2></div></div>
  <div class="education-row"><div><h3>Waseda University</h3><p>M.Eng. in Information, Production and Systems</p><p class="education-note">MEXT Scholar · Advised by Prof. Osamu Yoshie</p></div><span class="date">2024 — 2026</span></div>
  <div class="education-row"><div><h3>Southeast University</h3><p>B.Eng. in Traffic Engineering · School of Transportation</p></div><span class="date">2021 — 2025</span></div>
</section>
<section class="section research-section" id="research" aria-labelledby="research-title">
  <div class="section-heading"><div><span class="section-number">03 /</span><h2 id="research-title">Research</h2></div></div>
  {% bibliography %}
</section>
<section class="section" id="internships" aria-labelledby="internships-title">
  <div class="section-heading"><div><span class="section-number">04 /</span><h2 id="internships-title">Internships</h2></div></div>
  <div class="experience-row"><h3>JD.com</h3><div><p>Model Department</p><span>Generative recommendation</span></div></div>
  <div class="experience-row"><h3>X-Humanoid</h3><div><p>WFM System Team</p><span>Embodied VLM post-training</span></div></div>
  <div class="experience-row"><h3>Codesk Inc.</h3><div><p>AI Application</p><span>AIGC &amp; agents</span></div></div>
</section>
</div>
