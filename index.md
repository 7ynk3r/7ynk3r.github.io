---
layout: default
title: Home
---

<div class="home">
<section class="home-hero">
<h1 id="humans-machines-and-everything-in-between">Humans, Machines And Everything In Between</h1>

<img class="banner" src="{{ '/assets/index.png' | relative_url }}" alt="Banner">

<div class="intro" markdown="1">
Here I explore how AI is reshaping software development, share insights from
building systems at scale, and dive into the evolving landscape of engineering
leadership.

Whether you're navigating the shift from IC to management, adapting to
AI-powered development workflows, or just curious about the future of tech,
you'll find practical insights and honest perspectives here.
</div>
</section>

<section class="home-list" aria-label="Recent posts">
{% assign recent_posts_count = 0 %}

{% for post in site.posts %} {% if recent_posts_count < 5 %} {% assign
recent_posts_count = recent_posts_count | plus: 1 %}

<article class="post entry" data-pubdate="{{ post.date | date_to_xmlschema }}">
    <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time>
    <div class="entry-body">
    <h2><a href="{{ post.url }}">{{ post.title }}</a></h2>
    {% if post.description %}
    <div class="excerpt">
        {{ post.description }}
    </div>
    {% endif %}
    <a href="{{ post.url }}" class="read-more">Read more →</a>
    </div>
</article>
  {% endif %}
{% endfor %}

{% if recent_posts_count == 0 %}

<p class="archive-link">No recent posts. <a href="/archive">Check the archive →</a></p>
{% else %}
<p class="archive-link"><a href="/archive">View archived posts →</a></p>
{% endif %}
</section>
</div>
