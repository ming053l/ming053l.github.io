---
permalink: /blog/
title: "Blog"
author_profile: true
---

<h1 id="blog">Blog</h1>

<p class="blog-intro">Notes on research, the ideas that connect my work across fields, and things I learn along the way.</p>

{% assign posts = site.posts %}
{% if posts.size == 0 %}
<p class="blog-empty">First post coming soon.</p>
{% else %}
<ul class="blog-list">
{% for post in posts %}
  <li class="blog-item">
    <a class="blog-item__title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <p class="blog-meta">{{ post.date | date: "%B %-d, %Y" }}{% if post.tags and post.tags.size > 0 %} · {% for t in post.tags %}<span class="blog-tag">{{ t }}</span>{% endfor %}{% endif %}</p>
    {% if post.description %}<p class="blog-item__excerpt">{{ post.description }}</p>{% else %}<p class="blog-item__excerpt">{{ post.excerpt | strip_html | truncatewords: 40 }}</p>{% endif %}
  </li>
{% endfor %}
</ul>
{% endif %}
