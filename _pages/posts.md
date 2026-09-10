---
title: "Posts"
layout: brand
permalink: /posts/
---

<h1>All posts</h1>
<ul class="log">
{% for post in site.posts %}
  <li>
    <time datetime="{{ post.date | date: '%Y-%m-%d' }}">{{ post.date | date: "%Y-%m-%d" }}</time>
    <div>
      <a class="title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
      {% if post.excerpt %}<p class="gloss">{{ post.excerpt | strip_html | truncate: 120 }}</p>{% endif %}
    </div>
  </li>
{% endfor %}
</ul>
