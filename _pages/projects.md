---
layout: page
title: projects
permalink: /projects/
description: Digital health, information retrieval, and other software projects.
nav: true
published: true
nav_order: 2
horizontal: true
---

My recent projects focus on digital health and question answering over scientific papers. You can find more of my work on [GitHub](https://github.com/XINGYI-PU).

{% assign sorted_projects = site.projects | where_exp: 'item', 'item.parent_project == nil' | sort: 'importance' %}

<ol class="project-list">
  {% for project in sorted_projects %}
    {% assign version = site.projects | where: 'parent_project', project.url | first %}
    <li class="project-entry">
      <div class="project-category">{{ project.category | replace: '-', ' ' }}</div>
      <h2><a href="{{ project.url | relative_url }}">{{ project.title }}</a></h2>
      <p>{{ project.description }}</p>
      <div class="project-links">
        <a href="{{ project.url | relative_url }}">Project details <span aria-hidden="true">&rarr;</span></a>
        {% if version %}
          <a href="{{ project.github }}">WeChat Mini Program <span aria-hidden="true">↗</span></a>
          <a href="{{ version.github }}">{{ version.title }} <span aria-hidden="true">↗</span></a>
        {% elsif project.github %}
          <a href="{{ project.github }}">GitHub <span aria-hidden="true">↗</span></a>
        {% endif %}
      </div>
    </li>
  {% endfor %}
</ol>
