---
layout: page
title: Blog
permalink: /blog/
---
Longer thoughts, study notes, and what I'm learning.

<ul class="post-list">
  {% for p in site.posts %}
  <li>
    <a class="title" href="{{ p.url | relative_url }}">{{ p.title }}</a>
    <span class="meta">{{ p.date | date: "%Y-%m-%d" }}</span>
  </li>
  {% else %}
  <li><span class="meta">no posts yet.</span></li>
  {% endfor %}
</ul>
