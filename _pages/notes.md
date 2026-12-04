---
permalink: /notes/
title: "Notes"
excerpt: "Personal research notes and technical documents."
author_profile: true
---

# Notes

{% assign all_notes = site.notes | sort: "date", "last" | reverse %}
{% if all_notes.size > 0 %}
{% assign grouped_notes = all_notes | group_by: "category" %}
{% for group in grouped_notes %}
  <h2>{% if group.name == "" or group.name == nil %}General{% else %}{{ group.name }}{% endif %}</h2>
  <ul class="note-list">
    {% for note in group.items %}
    <li class="note-item">
      <div class="note-item-header">
        <a class="note-item-title" href="{{ note.url | relative_url }}">{{ note.title }}</a>
        {% if note.date %}<span class="note-item-date">{{ note.date | date: "%Y-%m-%d" }}</span>{% endif %}
        {% if note.tags and note.tags.size > 0 %}
          <span>
            {% for tag in note.tags %}
              <span class="note-tag">#{{ tag }}</span>
            {% endfor %}
          </span>
        {% endif %}
      </div>
      {% if note.summary and note.summary != "" %}
        <p class="note-item-summary">{{ note.summary }}</p>
      {% endif %}
    </li>
    {% endfor %}
  </ul>
{% endfor %}
{% else %}
<p class="placeholder-hint">No notes yet.</p>
{% endif %}
