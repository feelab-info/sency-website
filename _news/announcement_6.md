---
layout: post
date: 2026-12-10 18:30:00-0000
inline: false
title: Luís Martins defended his Master’s thesis on flexibility management in industrial kitchens

---
<div class='specialParagraph' markdown='1'>

Luís Martins successfully defended his Master’s thesis, “Data-Driven Flexibility Management in Industrial Kitchens,” at Instituto Superior Técnico, earning a final grade of 19 out of 20. The thesis was developed in the scope of the **SENCY** project and supervised by Hugo Morais and Lucas Pereira.

Industrial kitchens are among the most energy-intensive commercial facilities, yet their potential to provide flexibility to the power grid remains largely unexplored. Luís's work characterised the flexibility of industrial kitchen appliances, modelled their behaviour, and integrated this information into a real-time energy management framework. His results showed that this approach can reduce both energy consumption and power limit violations. Part of the work is described in the paper “A Real-Time Energy Management for Industrial Kitchens Based on Flexible Device Modeling.”

Luís spent the final stage of his thesis at Carnegie Mellon University as part of the CMU Portugal Visiting Students initiative, hosted by Professor Mario Bergés. There, he explored how industrial kitchens can take part in demand response services and flexibility markets.

His work is an important step towards making industrial kitchens active participants in future smart energy systems. Congratulations, Luís!


<!-- Change the folder inbetween the '' -->
**Photos**
<div class="gallery">
  {% for image in site.static_files %}
    {% if image.path contains '/assets/post_img/announcement_6/' %}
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