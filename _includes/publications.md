<h2 id="publications">Selected Publications</h2>
<ol class="papers">
{% for paper in site.data.publications.main %}
  <li>
    <div class="paper-preview">
      <span>{{ paper.venue }}</span>
      <img src="{{ paper.image }}" alt="{{ paper.image_alt | escape }}" loading="lazy">
    </div>
    <div>
      <h3><a href="{{ paper.resources.PDF }}">{{ paper.name }}</a></h3>
      <p>{{ paper.title }}</p>
      <p>{{ paper.authors | replace: 'Rasoul Sharifian', '<strong>Rasoul Sharifian</strong>' }}</p>
      {% if paper.journal %}<p><em>{{ paper.journal }}</em></p>{% endif %}
      <div class="paper-links">
        {% for resource in paper.resources %}
        <a href="{{ resource[1] }}" aria-label="{{ paper.name }} {{ resource[0] }}">{{ resource[0] }}</a>
        {% endfor %}
      </div>
      <p class="news-highlight">{{ paper.notes }}</p>
    </div>
  </li>
{% endfor %}
</ol>
<a href="{{ site.google_scholar | escape }}">View all publications on Google Scholar →</a>

<h2 id="phd-thesis">PhD Thesis &amp; Defence</h2>
<div class="thesis">
  <a href="{{ site.thesis_url }}" target="_blank" rel="noopener" aria-label="Open thesis on HAL in a new tab">
    <img src="./assets/img/thesis-cover.png" alt="" width="622" height="864" loading="lazy">
  </a>
  <div>
    <h3>Contributions to 3D Reconstruction and Deformable Registration from Images with Application to Minimally Invasive Surgery</h3>
    <p>Université Clermont Auvergne, France · 17 July 2026</p>
    <p>My thesis explores how to reconstruct 3D anatomy from surgical images and track how it deforms. I combined geometric computer vision, deep learning and differentiable physics to support augmented reality in minimally invasive surgery.</p>
    <p><strong>Supervisor</strong> · Prof. Adrien Bartoli<br>
    <strong>Co-supervisor</strong> · Dr. Navid Rabbani</p>
    <div class="thesis-links">
      <a class="thesis-primary" href="{{ site.thesis_url }}" target="_blank" rel="noopener" aria-label="Thesis on HAL (opens in a new tab)">
        <svg width="18" height="18" viewBox="0 0 24 24" aria-hidden="true"><path d="M5 2h9l5 5v15H5z M14 2v6h5 M9 12h6 M9 16h6"/></svg>
        Thesis
      </a>
      {% if site.defence_video %}
      <a href="{{ site.defence_video | escape }}" target="_blank" rel="noopener" aria-label="Defence Video (opens in a new tab)">
        <svg width="18" height="18" viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="10"/><path fill="currentColor" stroke="none" d="M9 7l8 5-8 5z"/></svg>
        Defence Video
      </a>
      {% endif %}
      {% if site.defence_slides %}
      <a href="{{ site.defence_slides | escape }}" target="_blank" rel="noopener" aria-label="Slides (opens in a new tab)">
        <svg width="18" height="18" viewBox="0 0 24 24" aria-hidden="true"><path d="M2 3h20 M4 3v13h16V3 M12 16v5 M8 21h8 M8 12l3-4 3 2 2-3"/></svg>
        Slides
      </a>
      {% endif %}
    </div>
  </div>
</div>
