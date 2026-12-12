---
title: "Junbo Qi"
layout: homelay
permalink: /
---
{% assign person = site.data.pi.first %}
<div markdown="0">
<section class="hero" aria-labelledby="hero-name">
  <div>
    <h1 id="hero-name">{{ person.name | escape }} <span lang="zh-CN">{{ person.chinese_name | escape }}</span></h1>
    <p class="research-area">{{ person.research_area | escape }}</p>
    <p class="intro">I work on foundation models with StepFun’s Multimodal Intelligence Team.</p>
    <div class="links profile-links">
      <a href="mailto:{{ site.email }}">{{ site.email }}</a>
      {% if person.github %}<a href="{{ person.github }}">GitHub</a>{% endif %}
      {% if person.dblp %}<a href="{{ person.dblp }}">DBLP</a>{% endif %}
      {% if person.scholar %}<a href="{{ person.scholar }}">Scholar</a>{% endif %}
      {% if person.cv %}<a href="{{ person.cv | relative_url }}">CV</a>{% endif %}
      {% if person.researchgate %}<a href="{{ person.researchgate }}">ResearchGate</a>{% endif %}
    </div>
  </div>
  <img class="surface" src="{{ '/images/surface.svg' | relative_url }}" alt="" width="380" height="260">
</section>

<section class="section" id="experience" aria-labelledby="work-title">
  <h2 id="work-title">Work</h2>
  <div>
    <h3>StepFun <span class="company-cn" lang="zh-CN">阶跃星辰</span></h3>
    <div class="entry role">
      <div><h4>Full-time</h4><p>{{ person.research_area | escape }}</p></div>
      <span class="date"><time datetime="2026-09">Sep 2026</time> – Present</span>
    </div>
    <div class="entry role">
      <div><h4>Pre-employment intern</h4><p>GUI agents</p></div>
      <span class="date"><time datetime="2026-04">Apr 2026</time> – <time datetime="2026-09">Sep 2026</time></span>
    </div>
  </div>
</section>

<section class="section" id="internships" aria-labelledby="internships-title">
  <h2 id="internships-title">Internships</h2>
  <div class="internships">
    <div><h3>JD.com <span>Model Department</span></h3><p>Post-training for generative recommendation</p></div>
    <div><h3>X-Humanoid <span>WFM System Team</span></h3><p>Post-training for embodied vision-language models</p></div>
    <div><h3>Codesk Inc. <span>AI Application</span></h3><p>Generative AI and agents</p></div>
  </div>
</section>

<section class="section" id="education" aria-labelledby="education-title">
  <h2 id="education-title">Education</h2>
  <div>
    <div class="entry">
      <div>
        <h3>Waseda University</h3>
        <p>M.Eng. in Information, Production and Systems</p>
        <p class="note">MEXT Scholar · Advised by Prof. Osamu Yoshie</p>
      </div>
      <span class="date">2024 – 2026</span>
    </div>
    <div class="entry">
      <div><h3>Southeast University</h3><p>B.Eng. in Traffic Engineering · School of Transportation</p></div>
      <span class="date">2021 – 2025</span>
    </div>
  </div>
</section>

<section class="section" id="research" aria-labelledby="research-title">
  <div class="research-label">
    <h2 id="research-title">Research</h2>
    <p class="note">* Equal contribution</p>
  </div>
  {% bibliography %}
</section>

<section class="section" id="contact" aria-labelledby="contact-title">
  <h2 id="contact-title">Contact</h2>
  <dl class="contacts">
    <dt>Email</dt><dd><a href="mailto:{{ site.email }}">{{ site.email }}</a></dd>
    {% if person.wechat %}<dt>WeChat</dt><dd class="wechat-id">{{ person.wechat | escape }}</dd>{% endif %}
    <dt id="social">Social</dt>
    <dd class="links">
      {% if person.bilibili %}<a href="{{ person.bilibili }}">Bilibili</a>{% endif %}
      {% if person.youtube %}<a href="{{ person.youtube }}">YouTube</a>{% endif %}
      <span class="note">{{ person.aliases | join: " / " | escape }}</span>
    </dd>
  </dl>
</section>
</div>
