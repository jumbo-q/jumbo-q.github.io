---
title: "Home"
layout: homelay
sitemap: false
permalink: /
---

<br/>
<style>
.home-intro {
  color: #444;
}

.home-intro a {
  color: #3f9f86;
}

.home-intro h2 {
  font-size: 1.25rem;
  font-weight: 700;
  color: #000;
}
</style>

<div class="home-intro" markdown="1">

## Hi, I'm Junbo Qi (戚俊博) 👋

I am an M.Eng. student (MEXT Scholar) at the **Graduate School of Information, Production and Systems, Waseda University**, advised by Prof. Osamu Yoshie. My research centers on **post-training multi-modal large language models** — RLHF/RLVR, preference optimization, and agentic reasoning — and how these ideas apply to **generative recommendation**, **information retrieval**, and **embodied / GUI agents**.

I currently work as an algorithm intern on the Multimodal Intelligence Team at **StepFun (阶跃星辰)**. Previously, I built and shipped end-to-end generative recommendation models at **JD.com**, worked on spatial-reasoning VLM post-training at **X-Humanoid**, and built generative pipelines and agents at **Codesk Inc.**

I enjoy turning research ideas into things that actually work in production, and I am always happy to chat about multi-modal LLMs, RL for recommendation, or embodied agents — feel free to reach out! 🙌

</div>

<div class="container">
<div class="row">
<center>
<img src="{{ "/images/banner-placeholder.svg" | relative_url }}" width="100%" style="opacity: 0.9;"/><br/>
  <br/>
</center>
</div>
</div>
<br/>

---

### [Publications](/publications/)

{% bibliography --query @*[keywords ^= main] %}

#### Other Works

{% bibliography --query @*[keywords != main] --max 1 %}

[See all publications ->](/publications/)
{: .publication-more-link}

---

### [Experience](/services/)

<div class="home-services">
{% for group in site.data.academic_services %}
<h4>{{ group.section }}</h4>
<ul>
  {% for item in group.items %}
    <li>{{ item }}</li>
  {% endfor %}
</ul>
{% endfor %}
</div>
