---
layout: default
title: Archive
---

<div class="archive-page">
<h1 id="all-posts">All Posts</h1>

<p class="archive-intro">Here's a complete list of all blog posts:</p>

<section class="home-list" aria-label="All posts">
{% for post in site.posts %}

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
{% endfor %}
</section>
</div>
