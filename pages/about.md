---
layout: Post
permalink: /about
title: About
content-type: static
---

<div class="manuscript-numbered">

{% for para in site.data.about.about %}
<p class="home-bio">{{ para }}</p>
{% endfor %}

{% if site.data.about.availability and site.data.about.availability != "" %}
<p class="home-availability">{{ site.data.about.availability }}</p>
{% endif %}

<div class="home-social">
{%- if site.data.about.cta_url -%}
  <a class="home-cta" href="{{ site.data.about.cta_url }}">{{ site.data.about.cta_label }}</a>
{%- endif -%}
{%- for link in site.data.social -%}
  {%- if link.label == "Email" and site.data.about.cta_url -%}{%- continue -%}{%- endif -%}
  {%- if link.url and link.url != "" -%}
    <a href="{{ link.url }}">{{ link.label }}</a>
  {%- endif -%}
{%- endfor -%}
</div>

{% include Ornament.html %}

{% assign work_items = site.data.work | where: "category", "work" %}
<h3 class="section-heading">Work</h3>
{% include SectionFeed.html data=work_items kind="work" %}

{% include Ornament.html %}

<h3 class="section-heading">Open source</h3>
{% include SectionFeed.html data=site.data.opensource kind="link" %}

{% include Ornament.html %}

{% assign fellowship_items = site.data.work | where: "category", "fellowship" %}
<h3 class="section-heading">Fellowships</h3>
{% include SectionFeed.html data=fellowship_items kind="work" %}

{% include Ornament.html %}

{% assign education_items = site.data.work | where: "category", "education" %}
<h3 class="section-heading">Education</h3>
{% include SectionFeed.html data=education_items kind="work" %}

{% include Ornament.html %}

<h3 class="section-heading">Volunteering</h3>
{% include SectionFeed.html data=site.data.volunteering kind="volunteering" %}

</div>
