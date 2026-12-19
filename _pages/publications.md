---
layout: page
permalink: /publications/
title: Theses
description: Here you can find the master theses developed in the scope of the SENCY project, in reversed chronological order.
years: [2026]
nav: false
logo_acronym: sency_logo_color.png
---

<div class=publications>

{% for y in page.years %}
  <h2 style="margin-bottom:0" class="year">{{y}}</h2>
  {% bibliography -f theses -q @*[year={{y}}]* %}
{% endfor %}

</div>