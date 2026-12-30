---
layout: homepage
---

## About Me

I am an R&D and Technology Transfer Engineer at [SurgAR](https://www.surgar-surgery.com/), working in close collaboration with [EnCoV](https://encov.ip.uca.fr/) and [CHU Clermont-Ferrand](https://www.chu-clermontferrand.fr/) to translate computer-vision research into surgical applications.

I hold a Ph.D. in Computer Vision, completed through a CIFRE industrial research programme under the supervision of Professor [Adrien Bartoli](https://encov.ip.uca.fr/ab/) and Dr. Navid Rabbani. My research focuses on 3D reconstruction, deformable registration, differentiable physics, and augmented reality for minimally invasive surgery. Before my Ph.D., I worked as a research engineer at [EnCoV](https://encov.ip.uca.fr/), [Institut Pascal (UCA/CNRS)](https://www.institutpascal.uca.fr/index.php/en/), and on X-ray imaging systems for industrial inspection and radiotherapy treatment planning. Outside research, I have several years of experience as a table-tennis player and coach.

## Research Interests

### Computer Vision
{: .research-topic }

3D reconstruction · Deformable registration · Geometric&nbsp;vision · Differentiable simulation and rendering

### Surgical Data Science
{: .research-topic }

Surgical navigation · Image-guided interventions · Surgical augmented reality · Clinical translation

### Multimodal Medical AI
{: .research-topic }

Multimodal learning · Vision-language models · Large language models

## News

<ul>
{% for item in site.data.news limit:5 %}
  <li>{{ item | markdownify | remove: '<p>' | remove: '</p>' }}</li>
{% endfor %}
</ul>

{% if site.data.news.size > 5 %}
<details class="news-archive">
  <summary><span>Show older news</span><span>Hide older news</span></summary>
  <ul>
  {% for item in site.data.news offset:5 %}
    <li>{{ item | markdownify | remove: '<p>' | remove: '</p>' }}</li>
  {% endfor %}
  </ul>
</details>
{% endif %}

{% include_relative _includes/publications.md %}
