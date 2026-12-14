---
layout: post
date: 2026-10-29 18:30:00-0000
inline: false
title: André Bento defended his Master’s thesis on NILM in industrial kitchens

---
<div class='specialParagraph' markdown='1'>

André Bento successfully defended his Master’s thesis, “Non-Intrusive Load Monitoring on Industrial Kitchen Data,” at Instituto Superior Técnico, earning a grade of 19 out of 20. The thesis was developed in the scope of the **SENCY** project and supervised by Lucas Pereira.

Non-Intrusive Load Monitoring (NILM) estimates the consumption of individual appliances using only an aggregate meter. Most research on it has focused on homes, while industrial kitchens, which are among the most energy-intensive sites in the service sector, have received almost no attention. André's work studied NILM in four real industrial kitchen datasets, including one commercial kitchen recorded over roughly three years.

The thesis found that how well an appliance can be recovered depends mainly on how detectable it is in the data, measured by its Appliance-to-Noise Ratio (ANR), rather than on the choice of model. André also proposed an interpretable, kitchen-aware model based on TabNet. It matched the error of the deep-learning baseline, Seq2Point, while also explaining which features drive each estimate. The same detectability limit held across all four kitchens, which suggests the approach generalises beyond the main site.

The work is now the basis for two research papers in development. Congratulations, André!

Read more <a href="https://fenix.tecnico.ulisboa.pt/cursos/meic-t/dissertacao/3098578385895929" target="_blank">about this thesis.</a>



<!-- Change the folder inbetween the '' -->
**Photos**
<div class="gallery">
  {% for image in site.static_files %}
    {% if image.path contains '/assets/post_img/announcement_5/' %}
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