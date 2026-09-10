---
title: "Categories"
layout: brand
permalink: /categories/
---

<h1>Categories</h1>
{% assign cats = site.posts | map: "categories" | join: "," | split: "," | uniq | sort %}
{% for cat in cats %}
  <h2 id="{{ cat | slugify }}">{{ cat }}</h2>
  <ul class="log">
  {% for post in site.posts %}
    {% if post.categories contains cat %}
    <li>
      <time datetime="{{ post.date | date: '%Y-%m-%d' }}">{{ post.date | date: "%Y-%m-%d" }}</time>
      <div><a class="title" href="{{ post.url | relative_url }}">{{ post.title }}</a></div>
    </li>
    {% endif %}
  {% endfor %}
  </ul>
{% endfor %}
