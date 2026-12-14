---
layout: post
date: 2026-07-10 18:30:00-0000
inline: false
title: The SENCY project was presented at the LARSYS 2026 annual meeting in Lisbon
---
<div class='specialParagraph' markdown='1'>

The **SENCY** project was presented at the 2026 Annual Meeting of LARSyS, the Associate Laboratory of Robotics and Engineering Systems, held on 13–14 July at the Rectory of the University of Lisbon.

Luís Martins, a researcher in the **SENCY** project, gave a talk titled “Energy Flexibility Management in Industrial Kitchens.” Industrial kitchens are among the most energy-intensive commercial facilities, yet their flexibility potential remains largely unexplored. The talk looked at how to characterise and model the flexibility of industrial kitchen appliances, and how to use that information in a real-time energy management framework.

Luís shared results showing that appliance flexibility can be characterised and that the approach reduced both energy consumption and power limit violations. The work is described in the paper “A Real-Time Energy Management for Industrial Kitchens Based on Flexible Device Modeling.” Current work focuses on integrating other flexibility resources and on taking part in demand response services and flexibility markets. It is one more step towards making industrial kitchens active participants in future smart energy systems.

This year's meeting celebrated 25 years of LARSyS. It brought together students, researchers and guests from academia, industry and public institutions for research pitches and sessions across the laboratory's five Thematic Lines.

<!-- Change the folder inbetween the '' -->
**Photos**
<div class="gallery">
  {% for image in site.static_files %}
    {% if image.path contains '/assets/post_img/announcement_3/' %}
      <div class="gallery-item">
        <img src="{{ image.path | relative_url }}" alt="{{ image.name }}" onclick="showFullscreen(this)">
      </div>
    {% endif %}
  {% endfor %}
</div>

<div class="fullscreen-preview">
  <button type="button" class="close-button" onclick="hideFullscreen()">
    &times;
  </button>
  <button type="button" class="nav-button left-button" onclick="navigateFullscreen(-1)">
    &lt;
  </button>
  <img src="" alt="">
  <p class="subtitle"></p> <!-- Element to display the subtitle -->
  <button type="button" class="nav-button right-button" onclick="navigateFullscreen(1)">
    &gt;
  </button>
</div>

<!-- End of the Gallery with full-screen preview -->

<br/>
<div style="width:100%; text-align:center">
<a href="#" onclick="window.history.back()">Back</a>
</div>

</div>

