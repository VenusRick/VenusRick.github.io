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

# About Me

<p class="placeholder-hint">Bio and research profile coming soon. Currently organizing personal research notes and technical documents here.</p>

<!-- 后续完善个人简介时，替换上面一行即可，例如：
I am a graduate student at ..., focusing on ...
-->

<span class="anchor" id="research-notes"></span>

# Research Notes

{% assign sorted_notes = site.notes | sort: "date", "last" | reverse %}
{% if sorted_notes.size > 0 %}
<ul class="note-list">
  {% for note in sorted_notes limit: 10 %}
  <li class="note-item">
    <div class="note-item-header">
      {% if note.date %}<span class="note-item-date">{{ note.date | date: "%Y-%m-%d" }}</span>{% endif %}
      {% if note.category and note.category != "" %}<span class="note-badge">{{ note.category }}</span>{% endif %}
      <a class="note-item-title" href="{{ note.url | relative_url }}">{{ note.title }}</a>
    </div>
    {% if note.summary and note.summary != "" %}
      <p class="note-item-summary">{{ note.summary }}</p>
    {% endif %}
  </li>
  {% endfor %}
</ul>
<p><a href="{{ '/notes/' | relative_url }}">View all notes by category &rarr;</a></p>
{% else %}
<p class="placeholder-hint">No research notes yet.</p>
{% endif %}

<span class="anchor" id="updates"></span>

# Updates

- *2026.12*: Homepage initialized for organizing personal research notes and documents.

<span class="anchor" id="publications"></span>

# Publications

<p class="placeholder-hint">Coming soon.</p>

<!-- 后续有论文时，可直接按下面模板解注释填写（带缩略图与会议标签）：
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Venue 2026</div><img src="{{ '/images/500x300.png' | relative_url }}" alt="paper teaser" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Paper Title Here](https://example.com)

**Your Name**, Co-author A, Co-author B

[**Paper**](https://example.com) | [**Code**](https://github.com/VenusRick)
- One-sentence summary of the method and main takeaway.
</div>
</div>
-->
