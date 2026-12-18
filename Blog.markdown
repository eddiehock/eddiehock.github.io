---
layout: page
title: "Blog"
permalink: /blog/
---
This is the hosting page for my blog, where I post personal writing! I am trying to contribute to this more often (aiming for once a week once football season ends).

{% for post in site.posts %}

<h3>
  <a href="{{ post.url | relative_url }}">
    {{ post.title }}
  </a>
</h3>

<small>{{ post.date | date: "%B %-d, %Y" }}</small>

{% endfor %}
