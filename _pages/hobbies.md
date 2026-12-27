---
layout: page
permalink: /hobbies/
title: hobbies
description: What I enjoy outside of research.
nav: true
nav_order: 4
---

<!-- Content is in _data/hobbies.yml -->
<div class="hobbies">
{% for hobby in site.data.hobbies %}
<section id="{{ hobby.name | slugify }}">
<h2><i class="{{ hobby.icon }}" aria-hidden="true"></i> {{ hobby.name }}</h2>
{% if hobby.text %}{{ hobby.text | markdownify }}{% endif %}
{% assign files = site.static_files | sort: 'path' %}
{% for group in hobby.photos %}
<h3>{{ group.title }}</h3>
<div class="hobby-photos">
{% for file in files %}
{% assign ext = file.extname | downcase %}
{% assign folder = file.path | remove: file.name %}
{% if folder == group.folder and ext != '.webp' and ext != '' %}
{% assign base = folder | append: file.basename | relative_url %}
<img src="{{ base }}-800.webp" srcset="{{ base }}-480.webp 480w, {{ base }}-800.webp 800w, {{ base }}-1400.webp 1400w" sizes="(min-width: 576px) 400px, 65vw" alt="{{ file.basename | replace: '-', ' ' | replace: '_', ' ' }}" loading="lazy" data-zoomable data-zoom-src="{{ base }}-1400.webp">
{% endif %}
{% endfor %}
</div>
{% endfor %}
{% for id in hobby.videos %}
<div class="hobby-video"><iframe src="https://www.youtube-nocookie.com/embed/{{ id }}" title="{{ hobby.name }} video" allow="encrypted-media; picture-in-picture; web-share" allowfullscreen loading="lazy"></iframe></div>
{% endfor %}
{% if hobby.link %}
<a class="btn btn-sm z-depth-0 hobby-link" role="button" href="{{ hobby.link.url | relative_url }}">{{ hobby.link.label }}</a>
{% endif %}
</section>
{% endfor %}
</div>
