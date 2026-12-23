---
layout: default
title: 首页
nav: home
---
<section class="hero">
  <img src="{{ '/assets/landscape.webp' | relative_url }}" width="1942" height="809" alt="" fetchpriority="high">
  <div class="intro">
    <h1>{{ site.title }}</h1>
    <p>{{ site.description }}</p>
    {% include social.html %}
  </div>
</section>

<section aria-labelledby="latest">
  <div class="section-heading">
    <h2 id="latest">最新文章</h2>
    <a href="{{ '/archive/' | relative_url }}">全部归档 {% include arrow.svg %}</a>
  </div>
  {% for post in site.posts limit:5 %}
  <article>
    <a class="entry" href="{{ post.url | relative_url }}">
      <div class="meta">
        <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%Y.%m.%d' }}</time>
        {% if post.categories.size > 0 %}<span>{{ post.categories | join: ' · ' | escape }}</span>{% endif %}
      </div>
      <div>
        <h3>{{ post.title | escape }}{% if post.subtitle %}<small>{{ post.subtitle | escape }}</small>{% endif %}</h3>
        <p>{{ post.excerpt | strip_html | strip | truncate: 95 | escape }}</p>
      </div>
      {% include arrow.svg %}
    </a>
  </article>
  {% endfor %}
</section>
