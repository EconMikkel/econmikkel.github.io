---
layout: editorial
title: "Research"
permalink: /research/
excerpt: "Articles, working papers, and applied projects."
author_profile: false
heading: "Working papers & ongoing projects"
dek: "Working papers and earlier research-assistance work in applied microeconometrics, migration, and survey methodology."
---

<header class="page-head">
  <div class="kicker">Research</div>
  <h1 class="page-head__title">{{ page.heading | default: page.title }}</h1>
  {% if page.dek %}<p class="page-head__dek">{{ page.dek }}</p>{% endif %}
  {% if site.author.citation_name %}<p class="cite-note">Preferred citation: <span>{{ site.author.citation_name }}</span></p>{% endif %}
</header>

{% for section in site.data.research.sections %}
  <section class="research-section">
    <div class="section-rule">
      <h2>{{ section.title }}</h2>
      <span class="rule"></span>
    </div>

    {% if section.items and section.items.size > 0 %}
      <ol class="pubs">
        {% for item in section.items %}
          {% include research-entry.html item=item %}
        {% endfor %}
      </ol>
    {% elsif section.empty_message %}
      <p class="empty-note">{{ section.empty_message }}</p>
    {% endif %}
  </section>
{% endfor %}

<script>
  document.addEventListener('click', function (e) {
    var t = e.target.closest('.pub__toggle');
    if (t) {
      var body = t.closest('.pub__body');
      var open = t.getAttribute('aria-expanded') !== 'true';
      body.querySelectorAll('.pub__toggle').forEach(function (b) { b.setAttribute('aria-expanded', 'false'); });
      body.querySelectorAll('.pub__panel').forEach(function (p) { p.hidden = true; });
      if (open) {
        t.setAttribute('aria-expanded', 'true');
        body.querySelector('[data-panel="' + t.dataset.target + '"]').hidden = false;
      }
      return;
    }
    var c = e.target.closest('.pub__copy');
    if (c) {
      var text = c.parentNode.querySelector('pre').textContent.trim();
      var done = function () { c.textContent = 'Copied'; setTimeout(function () { c.textContent = 'Copy'; }, 1600); };
      if (navigator.clipboard && navigator.clipboard.writeText) { navigator.clipboard.writeText(text).then(done, done); }
      else { var ta = document.createElement('textarea'); ta.value = text; document.body.appendChild(ta); ta.select(); try { document.execCommand('copy'); } catch (err) {} document.body.removeChild(ta); done(); }
    }
  });
</script>
