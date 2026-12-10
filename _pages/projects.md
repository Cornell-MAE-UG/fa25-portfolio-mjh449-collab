---
layout: default
title: Projects
permalink: /projects/
---

<h1>MAE Projects</h1>

<section class="semester" aria-labelledby="current-semester">
  <h2 id="current-semester">{{ site.current_semester | escape }}</h2>
  {% assign current_projects = site.projects | where: "semester", site.current_semester %}
  {% if current_projects.size > 0 %}
    {% include project-gallery.html projects=current_projects %}
  {% else %}
    <p class="semester-empty">{{ site.current_semester | escape }} projects will appear here as they’re added.</p>
  {% endif %}
</section>

<section class="semester" aria-labelledby="past-projects">
  <h2 id="past-projects">Past projects</h2>
  {% assign past_projects = site.projects | where_exp: "project", "project.semester != site.current_semester" %}
  {% assign spring_projects = past_projects | where: "semester", "Spring 2026" %}
  {% assign earlier_projects = past_projects | where_exp: "project", "project.semester != 'Spring 2026'" %}
  {% assign archived_projects = spring_projects | concat: earlier_projects %}
  {% include project-gallery.html projects=archived_projects %}
</section>
