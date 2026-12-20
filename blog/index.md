---
layout: default
title: Blog.html
---

# d/Dev's Blog

It is pointless, but it is mine. I try to maintain a positive outlook. For example; I will not make a post about all the ways GenAI sucks (it does), but I will post about things that can be done in spite of it, or to lessen its impact on myself.

I write about whatever captures my interest long enough to spawn a blog post, which is the most unhelpful description I can think of.

Games, technology, social mechinations adjacant to those things, because there certainly are not enough blog about those things already.

---

<ul>
{% for post in site.posts %}
    {% if post.hidden != "true" %}
        <li><a href="{{ post.url }}" title="{{ post.title }}"><img src="{{ post.icon }}" title="{{ post.title }}"/>{{ post.title }}</a> | {{ post.description }} | {{ post.date | date: '%B %-d, %Y' }}</li>
    {% endif %}
{% endfor %}
</ul>