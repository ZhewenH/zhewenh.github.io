---
layout: page
permalink: /cv/
title: CV
nav: false
nav_order: 5
description: Curriculum vitae document.
---

{% assign cv_pdf = site.data.home.profile.cv_pdf | default: '/assets/pdf/example_pdf.pdf' %}
{% assign cv_version = site.time | date: '%s' %}
{% assign cv_url = cv_pdf | relative_url | append: '?v=' | append: cv_version %}

<p>
  <a href="{{ cv_url | escape }}">Open CV PDF</a>
</p>

<iframe
  src="{{ cv_url | escape }}"
  title="CV PDF"
  style="width: 100%; min-height: 82vh; border: 1px solid #d9e0e8; border-radius: 8px;"
></iframe>
