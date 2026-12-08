---
layout: page
permalink: /blog/
title: Blog
description: Technical notes on efficient reasoning, KV cache reuse, and LLM serving systems.
nav: true
nav_order: 3
---

<style>
  .blog-index-list {
    list-style: none;
    padding: 0;
    margin: 24px 0 0;
  }
  .blog-index-item {
    padding: 20px 0;
    border-bottom: 1px solid var(--global-divider-color, #e2e8f0);
  }
  .blog-index-item:first-child {
    border-top: 1px solid var(--global-divider-color, #e2e8f0);
  }
  .blog-index-meta {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 8px;
    font-size: 0.85rem;
    color: var(--global-text-color-light, #64748b);
    margin-bottom: 6px;
  }
  .blog-index-title {
    margin: 0 0 8px;
    font-size: 1.3rem;
    font-weight: 600;
    line-height: 1.35;
  }
  .blog-index-desc {
    margin: 0 0 10px;
    font-size: 0.95rem;
    line-height: 1.6;
  }
  .blog-index-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
  }
  .blog-index-tag {
    font-size: 0.78rem;
    padding: 2px 8px;
    border-radius: 999px;
    border: 1px solid var(--global-divider-color, #cbd5e1);
    color: var(--global-text-color-light, #64748b);
  }
</style>

<ul class="blog-index-list">
  {% for post in site.posts %}
    <li class="blog-index-item">
      <div class="blog-index-meta">
        <span>{{ post.date | date: "%B %-d, %Y" }}</span>
        <span>·</span>
        <span>EN / 简体中文</span>
      </div>
      <h3 class="blog-index-title">
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      </h3>
      {% if post.description %}
        <p class="blog-index-desc">{{ post.description }}</p>
      {% endif %}
      {% if post.tags and post.tags.size > 0 %}
        <div class="blog-index-tags">
          {% for tag in post.tags %}
            <span class="blog-index-tag">#{{ tag }}</span>
          {% endfor %}
        </div>
      {% endif %}
    </li>
  {% endfor %}
</ul>
