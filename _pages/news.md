---
title: "News"
permalink: /news/
layout: single
author_profile: true
---

<hr style="
  margin: 0.5em 0 1.2em 0;
  border: none;
  border-top: 1px solid #e5e5e5;
">

{% assign news_items = site.data.news %}  

{% for item in news_items %}

{% comment %} ---------- Anchor slug for direct linking ---------- {% endcomment %}
{% assign slug = item.date | append: "-" | append: item.title
  | downcase
  | replace: "&", "and"
  | replace: "—", "-"
  | replace: "–", "-"
  | replace: ":", ""
  | replace: ".", ""
  | replace: ",", ""
  | replace: "'", ""
  | replace: '"', ""
  | replace: "(", ""
  | replace: ")", ""
  | replace: "/", "-"
  | replace: "?", ""
  | replace: " ", "-"
%}

<div id="{{ slug }}" style="scroll-margin-top: 110px;">

  {% if item.type %}
    {% assign t = item.type | downcase %}

    {% if t == "publication" %}
      {% assign color = "#2b6cb0" %}
    {% elsif t == "newsletter" %}
      {% assign color = "#2f855a" %}
    {% elsif t == "talk" %}
      {% assign color = "#805ad5" %}
    {% elsif t == "presentation" %}
      {% assign color = "#b7791f" %}
    {% elsif t == "award" %}
      {% assign color = "#c53030" %}
    {% elsif t == "grant" %}
      {% assign color = "#1a202c" %}
    {% elsif t == "media" %}
      {% assign color = "#2c7a7b" %}
    {% elsif t == "service" %}
      {% assign color = "#4a5568" %}
    {% elsif t == "workshops" %}
      {% assign color = "#dd6b20" %}
    {% elsif t == "appointment" %}
      {% assign color = "#F76900" %}
    {% elsif t == "professional achievement" %}
      {% assign color = "#0F766E" %}
    {% else %}
      {% assign color = "#555" %}
    {% endif %}

    <span style="
      display: inline-block;
      font-size: 0.75em;
      font-weight: 600;
      letter-spacing: 0.06em;
      color: {{ color }};
      border: 1px solid {{ color }};
      padding: 3px 10px;
      border-radius: 14px;
      margin-bottom: 2px;">
      {{ item.type | upcase }}
    </span>
  {% endif %}

  <h3 style="margin-top: 6px; margin-bottom: 2px;">
    {{ item.title }}
  </h3>

  <span style="color: #666; font-size: 0.95em;">
    {{ item.date | date: "%B %d, %Y" }}
  </span>

</div>

{% if item.description %}
<p>{{ item.description }}</p>
{% endif %}

{% if item.links %}
<p>
  {% for l in item.links %}
    <a href="{{ l.url }}" target="_blank" rel="noopener noreferrer">
      {{ l.label }}
    </a>{% unless forloop.last %} · {% endunless %}
  {% endfor %}
</p>
{% endif %}

{% if item.image %}
<img src="{{ item.image }}"
     alt="{{ item.title }}"
     style="
       width: 100%;
       max-width: 500px;
       height: auto;
       border-radius: 6px;
       margin-bottom: 6px;
       display: block;
     ">
{% endif %}

<hr style="margin: 1.5em 0; border: none; border-top: 1px solid #f0f0f0;">

{% endfor %}
