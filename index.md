---
layout: default
title: Home
---

## Latest Transmissions

{% for post in site.posts %}
<article>
    <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
    <span class="post-meta">{{ post.date | date: "%B %d, %Y" }}</span>
    <p>{{ post.excerpt }}</p>
    <a href="{{ post.url | relative_url }}" style="font-family: var(--header-font); font-size: 0.9rem;">[ Read Protocol ]</a>
</article>
{% endfor %}
