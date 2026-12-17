---
layout: single
title: About Me
permalink: /
---

I'm {{ site.author.name }}, an AI researcher interested in how machines learn from limited experience.

When an AI system gets stuck, should it keep refining its current strategy or look for a different way to represent the problem? I study this question through the lens of **exploration and exploitation in abstract spaces**.

My [research statement]({{ site.baseurl }}/research/) describes how I would test these ideas and the kind of learning system I hope to build. For more on my background, see my <a href="{{ site.baseurl }}{{ site.author.cv | escape }}" target="_blank" rel="noopener" type="application/pdf">CV</a>.

<h2 class="updates-title">Updates</h2>

<ul class="updates">
  <li>
    <time datetime="2026-12">Dec 2026</time>
    <span><a href="https://openreview.net/forum?id=KcuZahGSPv">BlendPO</a> was accepted at ICLR 2027.</span>
  </li>
  <li>
    <time datetime="2026-10">Oct 2026</time>
    <span>Our <a href="https://aclanthology.org/2026.findings-emnlp.2215/">speech and text alignment paper</a> appeared in Findings of EMNLP 2026.</span>
  </li>
  <li>
    <time datetime="2026-06">Jun 2026</time>
    <span><a href="https://arxiv.org/abs/2604.00383">Mine-JEPA</a> was an oral presentation at the CVPR 2026 MaCVi Workshop.</span>
  </li>
  <li>
    <time datetime="2023-05">May 2023</time>
    <span><a href="https://doi.org/10.1145/3583120.3586968">Mosaic</a> appeared in the IPSN 2023 proceedings.</span>
  </li>
</ul>

## Selected Publications

{% for paper in site.data.publications %}
{% if paper.selected %}
{% include paper.html %}
{% endif %}
{% endfor %}

[View all publications]({{ site.baseurl }}/publications/)
