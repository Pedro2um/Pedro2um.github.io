---
layout: default
title: Home
---

<header class="hero">
  <div class="hero__content">
    <p class="hero__subtitle">{{ site.description }}</p>
    <h1 class="hero__title">{{ site.title }}</h1>
    <p class="hero__lead">
      Exploring data science, software engineering, and research with a taste for clear thinking and clean solutions.
    </p>
    <div class="hero__actions">
      <a class="hero__link" href="mailto:{{ site.author.email }}"><i class="fa fa-envelope"></i><span>Email</span></a>
      <a class="hero__link" href="https://github.com/{{ site.github_username }}" target="_blank" rel="noreferrer"><i class="fa fa-github"></i><span>GitHub</span></a>
      <a class="hero__link" href="/about"><i class="fa fa-user"></i><span>About Me</span></a>
    </div>
  </div>
</header>

<section class="posts" aria-label="Recent articles">
  <div class="posts__header">
    <h2>Latest Posts</h2>
  </div>
  <div class="posts__grid">
    {% for post in site.posts %}
    <article class="post-card">
      <a class="post-card__date" href="{{ post.url }}">
        <span class="post-card__day">{{ post.date | date: "%d" }}</span>
        <span class="post-card__month">{{ post.date | date: "%b %Y" }}</span>
      </a>
      <div class="post-card__body">
        <a href="{{ post.url }}" class="post-card__title">{{ post.title }}</a>
        <p class="post-card__excerpt">{{ post.excerpt | strip_html | strip_newlines | truncate: 180 }}</p>
        {% if post.tags %}
        <div class="post-card__tags">
          {% for tag in post.tags %}
          <span>{{ tag }}</span>
          {% endfor %}
        </div>
        {% endif %}
      </div>
    </article>
    {% endfor %}
  </div>
</section>
