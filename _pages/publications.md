---
title: "MoS Lab - Publications"
layout: gridlay
excerpt: "MoS Lab -- Publications."
sitemap: true
permalink: /en/publications/
hreflang: true
alt_en: "/en/publications/"
alt_zh: "/publications/"
---

{::nomarkdown}
<section class="pub-page-head">
  <p class="eyebrow">Publications</p>
  <h1>Selected work from MoS Lab and collaborators.</h1>
  <p>Research spanning public transit resilience, travel behavior, mobility AI, and sustainable urban systems.</p>
  <div class="pub-legend">
    <span><sup class="author-corresponding">*</sup> Corresponding author</span>
    <span><sup class="author-equal">&dagger;</sup> Equal contribution</span>
  </div>
</section>

<section class="full-list-note">
  <p>For the most recent publication list, please visit <a href="https://scholar.google.com/citations?user=ORhrfXoAAAAJ&hl=en"><strong><i class="ai ai-google-scholar"></i> Google Scholar</strong></a>.</p>
</section>

{% assign years = site.data.publist | map: "year" | compact | uniq | sort | reverse %}

<!-- Journal Articles: cards grouped by year, with jump-nav and collapsible year groups -->
{% assign journal_total = site.data.publist | where: "type", 2 | size %}
{% assign jnum = journal_total %}
<section class="publication-list">
  <h2 class="pub-section-title">Journal Articles</h2>

  <nav class="pub-year-nav" aria-label="Jump to year">
    <span class="pub-year-nav-label">Jump to:</span>
    <button type="button" class="pub-year-nav-section pub-featured-toggle" id="featured-toggle" aria-pressed="false">★ Featured only</button>
{% for year in years %}
{% assign date = year | plus: 0 %}
{% assign containsJournal = false %}
{% for publi in site.data.publist %}
{% if publi.year == date and publi.type == 2 %}{% assign containsJournal = true %}{% endif %}
{% endfor %}
{% if containsJournal %}<a href="#journal-{{ year }}">{{ year }}</a>{% endif %}
{% endfor %}
    <a class="pub-year-nav-section" href="#book">Book Chapters ↓</a>
    <a class="pub-year-nav-section" href="#conference">Conference Papers ↓</a>
    <a class="pub-year-nav-section" href="#working">Preprints &amp; Working Papers ↓</a>
  </nav>

{% for year in years %}
{% assign date = year | plus: 0 %}
{% assign containsJournal = false %}
{% for publi in site.data.publist %}
{% if publi.year == date and publi.type == 2 %}{% assign containsJournal = true %}{% endif %}
{% endfor %}
{% if containsJournal %}
  <div class="pub-year-group" id="journal-{{ year }}">
    <button type="button" class="pub-year pub-year-toggle" aria-expanded="true">
      <span class="pub-year-caret" aria-hidden="true">▾</span>{{ year }}
    </button>
    <div class="pub-year-body">
  {% for publi in site.data.publist %}
  {% if publi.year == date and publi.type == 2 %}
  {% include publication_card.html pub=publi num=jnum %}
  {% assign jnum = jnum | minus: 1 %}
  {% endif %}
  {% endfor %}
    </div>
  </div>
{% endif %}
{% endfor %}
</section>

<!-- Book Chapters: plain stacked list, grouped by year -->
<section class="publication-list" id="book">
  <h2 class="pub-section-title">Book Chapters</h2>
  <div class="pub-line-list">
{% for year in years %}
{% assign date = year | plus: 0 %}
{% assign containsBook = false %}
{% for publi in site.data.publist %}
{% if publi.year == date and publi.type == 3 %}{% assign containsBook = true %}{% endif %}
{% endfor %}
{% if containsBook %}
  <h3 class="pub-year-plain">{{ year }}</h3>
  {% for publi in site.data.publist %}
  {% if publi.year == date and publi.type == 3 %}
  {% include publication_line.html pub=publi %}
  {% endif %}
  {% endfor %}
{% endif %}
{% endfor %}
  </div>
</section>

<!-- Conference Papers: plain stacked list (no boxes), grouped by year -->
<section class="publication-list" id="conference">
  <h2 class="pub-section-title">Conference Papers</h2>
  <div class="pub-line-list">
{% for year in years %}
{% assign date = year | plus: 0 %}
{% assign containsConference = false %}
{% for publi in site.data.publist %}
{% if publi.year == date and publi.type == 1 %}{% assign containsConference = true %}{% endif %}
{% endfor %}
{% if containsConference %}
  <h3 class="pub-year-plain">{{ year }}</h3>
  {% for publi in site.data.publist %}
  {% if publi.year == date and publi.type == 1 %}
  {% include publication_line.html pub=publi %}
  {% endif %}
  {% endfor %}
{% endif %}
{% endfor %}
  </div>
</section>

<!-- Preprints and Working Papers: plain stacked list (no boxes), no year headings -->
<section class="publication-list" id="working">
  <h2 class="pub-section-title">Preprints and Working Papers</h2>
  <div class="pub-line-list">
{% for publi in site.data.publist %}
{% if publi.type == 4 %}
  {% include publication_line.html pub=publi %}
{% endif %}
{% endfor %}
  </div>
</section>

<script>
(function () {
  document.querySelectorAll('.pub-year-toggle').forEach(function (btn) {
    btn.addEventListener('click', function () {
      var group = btn.closest('.pub-year-group');
      var expanded = btn.getAttribute('aria-expanded') === 'true';
      btn.setAttribute('aria-expanded', String(!expanded));
      group.classList.toggle('is-collapsed', expanded);
    });
  });

  // Featured-only filter
  var toggle = document.getElementById('featured-toggle');
  if (toggle) {
    toggle.addEventListener('click', function () {
      var on = !document.body.classList.contains('show-featured-only');
      document.body.classList.toggle('show-featured-only', on);
      toggle.setAttribute('aria-pressed', String(on));
      toggle.textContent = on ? '★ Showing featured ✕' : '★ Featured only';
      // Hide every non-featured journal card
      document.querySelectorAll('.pub-card').forEach(function (c) {
        c.style.display = (on && !c.classList.contains('pub-card-featured')) ? 'none' : '';
      });
      // Hide year groups with no featured paper; expand the rest
      document.querySelectorAll('.pub-year-group').forEach(function (group) {
        var hasFeatured = group.querySelector('.pub-card-featured');
        group.style.display = (on && !hasFeatured) ? 'none' : '';
        if (on && hasFeatured) group.classList.remove('is-collapsed');
      });
      // Hide the Conference and Working sections (no featured papers there)
      ['book', 'conference', 'working'].forEach(function (id) {
        var s = document.getElementById(id);
        if (s) s.style.display = on ? 'none' : '';
      });
    });
  }
})();
</script>
{:/nomarkdown}
