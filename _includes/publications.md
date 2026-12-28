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
  <a href="{{ site.thesis_pdf }}" tabindex="-1" aria-hidden="true">
    <img src="./assets/img/thesis-cover.png" alt="" width="622" height="864" loading="lazy">
  </a>
  <div>
    <h3>Contributions to 3D Reconstruction and Deformable Registration from Images with Application to Minimally Invasive Surgery</h3>
    <p>Université Clermont Auvergne, France · 17 July 2026</p>
    <p><strong>Supervisor</strong> · Prof. Adrien Bartoli<br>
    <strong>Co-supervisor</strong> · Dr. Navid Rabbani</p>
    <div class="paper-links">
      <a href="{{ site.thesis_pdf }}">Thesis PDF</a>
      {% if site.defence_slides %}<a href="{{ site.defence_slides | escape }}">Defence Slides</a>{% endif %}
      {% if site.defence_video %}<a href="{{ site.defence_video | escape }}">Defence Video</a>{% endif %}
    </div>
  </div>
</div>
