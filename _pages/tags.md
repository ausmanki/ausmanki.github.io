---
title: "Tags"
layout: brand
permalink: /tags/
---

<h1>Tags</h1>
{% assign all_tags = site.posts | map: "tags" | join: "," | split: "," | uniq | sort %}
{% for tag in all_tags %}
  <h2 id="{{ tag | slugify }}">{{ tag }}</h2>
  <ul class="log">
  {% for post in site.posts %}
    {% if post.tags contains tag %}
    <li>
      <time datetime="{{ post.date | date: '%Y-%m-%d' }}">{{ post.date | date: "%Y-%m-%d" }}</time>
      <div><a class="title" href="{{ post.url | relative_url }}">{{ post.title }}</a></div>
    </li>
    {% endif %}
  {% endfor %}
  </ul>
{% endfor %}
