---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<span class="anchor" id="about-me"></span>

# About

I am currently a Ph.D. student. My research interests focus on **Encrypted Traffic Classification** and **Network Traffic Analysis**.

This site primarily organizes my personal research notes and technical documents. Feel free to contact me via [yuqiming1014@gmail.com](mailto:yuqiming1014@gmail.com).

<span class="anchor" id="notes"></span>

# Notes

{% assign sorted_notes = site.notes | sort: "date", "last" | reverse %}
{% if sorted_notes.size > 0 %}
<ul class="note-list">
  {% for note in sorted_notes limit: 10 %}
  <li class="note-item">
    <div class="note-item-header">
      <a class="note-item-title" href="{{ note.url | relative_url }}">{{ note.title }}</a>
      {% if note.category and note.category != "" %}<span class="note-badge">{{ note.category }}</span>{% endif %}
      {% if note.date %}<span class="note-item-date">{{ note.date | date: "%Y-%m-%d" }}</span>{% endif %}
    </div>
    {% if note.summary and note.summary != "" %}
      <p class="note-item-summary">{{ note.summary }}</p>
    {% endif %}
  </li>
  {% endfor %}
</ul>
<p><a href="{{ '/notes/' | relative_url }}">All notes &rarr;</a></p>
{% else %}
<p class="placeholder-hint">No notes yet.</p>
{% endif %}
