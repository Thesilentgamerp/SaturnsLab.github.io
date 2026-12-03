---
layout: page
title: Writeups
permalink: /writeups/
---
Labs, rooms, and CTF challenges. Only retired or practice content goes here (see the README for my publishing rules).

<ul class="post-list">
  {% assign ws = site.writeups | sort: "date" | reverse %}
  {% for w in ws %}
  <li>
    <a class="title" href="{{ w.url | relative_url }}">{{ w.title }}</a>
    <span class="meta">{{ w.date | date: "%Y-%m-%d" }}{% if w.platform %} · {{ w.platform }}{% endif %}{% if w.difficulty %} · {{ w.difficulty }}{% endif %}</span>
  </li>
  {% else %}
  <li><span class="meta">no writeups yet.</span></li>
  {% endfor %}
</ul>
