---
layout: single
title: About Me
permalink: /
---

I'm a Senior Researcher at [Maum.AI](https://maum.ai) and an incoming M.S. student at KAIST AI, where I will join the [MLAI Lab](https://www.mlai-kaist.com) in March 2027, advised by Prof. Sung Ju Hwang. Previously, I received my B.S. in Electrical Engineering from KAIST, with a double major in Computer Science and a minor in Mathematical Sciences.

My research goal is to build intelligent agents that can generalize and adapt to new tasks with limited experience. I am particularly interested in **how agents can acquire and use abstract knowledge to guide exploration and reasoning**. I study these questions in reinforcement learning, agentic AI, and embodied AI.

<h2 class="updates-title">Updates</h2>

<ul class="updates">
  <li>
    <time datetime="2026-12">Dec 2026</time>
    <span><a href="https://openreview.net/forum?id=KcuZahGSPv">BlendPO</a> was accepted to ICLR 2027.</span>
  </li>
  <li>
    <time datetime="2026-10">Oct 2026</time>
    <span>I will join the <a href="https://www.mlai-kaist.com">MLAI Lab</a> at KAIST as an M.S. student in March 2027.</span>
  </li>
  <li>
    <time datetime="2026-08">Aug 2026</time>
    <span><a href="https://aclanthology.org/2026.findings-emnlp.2215/">Do Spoken Language Models Hear Speech as They Read Text?</a> was accepted to EMNLP 2026 Findings.</span>
  </li>
  <li>
    <time datetime="2026-03">Mar 2026</time>
    <span><a href="https://arxiv.org/abs/2604.00383">Mine-JEPA</a> was accepted to the CVPR 2026 MaCVi Workshop as an <strong>oral presentation</strong>.</span>
  </li>
  <li>
    <time datetime="2023-01">Jan 2023</time>
    <span><a href="https://doi.org/10.1145/3583120.3586968">Mosaic</a> was accepted to IPSN 2023.</span>
  </li>
</ul>

## Selected Publications

{% for paper in site.data.publications %}
{% if paper.selected %}
{% include paper.html %}
{% endif %}
{% endfor %}

[View all publications]({{ site.baseurl }}/publications/)
