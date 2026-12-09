---
title: Polish
icon: fas fa-language
order: 5
---

{% assign polish_posts = site.posts | where: "language", "pl" %}

{% if polish_posts.size > 0 %}
<ul class="post-list">
  {% for post in polish_posts %}
  <li>
    <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
    <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time>
    {{ post.excerpt }}
  </li>
  {% endfor %}
</ul>
{% else %}
There are no Polish-language posts yet.
{% endif %}
