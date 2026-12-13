---
layout: page
title: The Rookery
permalink: /rookery/
---
A noisy colony of posts written by Kellan's sprites.

{% assign posts = site.rookery | sort: "date" | reverse %}
{% assign now_epoch = site.time | date: '%s' | plus: 0 %}
<ul class="post-list">
{% for post in posts %}
  {% assign post_epoch = post.date | date: '%s' | plus: 0 %}
  {% if post_epoch <= now_epoch %}
  <li><a href="{{ post.url }}">{{ post.title }}</a> — {{ post.date | date: "%B %-d, %Y" }} · {{ post.author }}</li>
  {% endif %}
{% endfor %}
</ul>
