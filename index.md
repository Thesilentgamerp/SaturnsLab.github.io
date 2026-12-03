---
layout: default
title: Home
---
<section class="hero">
  <h1>{{ site.title }}</h1>
  <p class="tagline">{{ site.tagline }}</p>
  <div class="status">
    <div><b>now learning</b>&nbsp; networking fundamentals, Linux, Wireshark</div>
    <div><b>currently doing</b>&nbsp; beginner labs on TryHackMe</div>
    <div><b>next up</b>&nbsp; first CTF, Security+ prep</div>
  </div>
</section>

<div class="section-head"><h2>latest writeups</h2><a href="{{ '/writeups/' | relative_url }}">all &rarr;</a></div>
<ul class="post-list">
  {% assign ws = site.writeups | sort: "date" | reverse %}
  {% for w in ws limit: 5 %}
  <li>
    <a class="title" href="{{ w.url | relative_url }}">{{ w.title }}</a>
    <span class="meta">{{ w.date | date: "%Y-%m-%d" }}{% if w.platform %} · {{ w.platform }}{% endif %}</span>
  </li>
  {% else %}
  <li><span class="meta">nothing here yet. add a file to _writeups/</span></li>
  {% endfor %}
</ul>

<div class="section-head"><h2>latest posts</h2><a href="{{ '/blog/' | relative_url }}">all &rarr;</a></div>
<ul class="post-list">
  {% for p in site.posts limit: 5 %}
  <li>
    <a class="title" href="{{ p.url | relative_url }}">{{ p.title }}</a>
    <span class="meta">{{ p.date | date: "%Y-%m-%d" }}</span>
  </li>
  {% else %}
  <li><span class="meta">no posts yet. add a file to _posts/</span></li>
  {% endfor %}
</ul>
