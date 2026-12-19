---
layout: default
title: Projects.html
---

The following are my main project I am working on, or have worked on in the past.

None of these use Generative AI in any capacity.

Not code, not art, not anything. May GenAI shirvel and die, and those who champion it either turn away from it for the better, or become nothing.

![No AI Notice](/assets/img/no-ai.png){:.centered}

<p>
{% for project in site.projects %}
	<hr>
	<a href="{{ project.url }}" title="{{ project.title }}"><img src="{{ project.icon }}" title="{{ project.title }}" width="128" height="128" href="{{ project.url }}"/></a>
	<a href="{{ project.url }}" title="{{ project.title }}"><h1>{{ project.title}}</h1></a>
	{{ project.desc }}
{% endfor %}
<hr>