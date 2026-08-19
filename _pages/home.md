---
title: "Junbo Qi"
layout: homelay
sitemap: false
permalink: /
# banner_image: /images/your-banner.jpg  # add your banner image to /images and uncomment this line
---

<div class="home-intro" markdown="1">

Multimodal Intelligence Team, StepFun (阶跃星辰). Working on foundation models.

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

---

### Publications

{% bibliography %}

---

### Experience

<ul class="experience-list">
  <li><b>StepFun</b> (阶跃星辰) — Multimodal Intelligence Team, foundation models</li>
  <li><b>JD.com</b> — Model Department, generative recommendation</li>
  <li><b>X-Humanoid</b> — WFM System Team, embodied VLM post-training</li>
  <li><b>Codesk Inc.</b> — AI Application, AIGC / agents</li>
</ul>
