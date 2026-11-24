
---
layout: default
title: Engineering Projects
permalink: /projects/
---

<h1>Engineering Projects</h1>

<p class="portfolio-intro">
  A selection of my work in mechanical design, robotics,
  computational modeling, and engineering analysis.
</p>

{% assign categories = "Research,Robotics,Academic,Personal" | split: "," %}
{% assign visible_projects = site.projects | where_exp: "project", "project.hidden != true" %}

{% for category in categories %}
  {% assign category_projects = visible_projects | where: "category", category %}

  {% if category_projects.size > 0 %}

    <section class="portfolio-section">

      {% case category %}
        {% when "Research" %}
          <h2>Research & Simulation</h2>
        {% when "Robotics" %}
          <h2>Robotics & Mechanical Design</h2>
        {% when "Academic" %}
          <h2>Academic Projects</h2>
        {% when "Personal" %}
          <h2>Personal Projects</h2>
      {% endcase %}

      <div class="portfolio-grid">

        {% for project in category_projects %}
          <a class="portfolio-card" href="{{ project.url | relative_url }}">

            {% if project.image and project.image != empty %}
              <img class="portfolio-thumbnail"
                   src="{{ project.image | relative_url }}"
                   alt="{{ project.title }}">
            {% endif %}

            <div class="portfolio-card-content">

              <h3>{{ project.title }}</h3>

              <p>{{ project.description }}</p>

              {% if project.technologies %}
                <div class="portfolio-tags">
                  {% for technology in project.technologies %}
                    {% unless technology == "N/A" %}
                      <span>{{ technology }}</span>
                    {% endunless %}
                  {% endfor %}
                </div>
              {% endif %}

              <span class="portfolio-link">View Project &rarr;</span>

            </div>
          </a>
        {% endfor %}

      </div>
    </section>

  {% endif %}
{% endfor %}
