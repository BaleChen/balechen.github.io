---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% include base_path %}

<p class="publication-scholar-note">* denotes equal contribution. {% if site.author.googlescholar %}A full list is on my <a href="{{ site.author.googlescholar }}">Google Scholar profile</a>.{% endif %}</p>

{% assign pubs = site.publications | reverse %}

<h2 class="publication-section">Conference papers</h2>
{% for post in pubs %}{% if post.category == "conference" %}
  {% include publication-entry.html %}
{% endif %}{% endfor %}

<h2 class="publication-section">Under review</h2>
{% for post in pubs %}{% if post.category == "preprint" %}
  {% include publication-entry.html %}
{% endif %}{% endfor %}

<h2 class="publication-section">Preprints</h2>
{% for post in pubs %}{% if post.category == "report" %}
  {% include publication-entry.html %}
{% endif %}{% endfor %}
