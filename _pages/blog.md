---
layout: blog
title: "HRV, Stress, and Recovery with Apple Watch"
description: "How HRV, stress, and recovery show up on Apple Watch, and how to read the patterns."
permalink: /blog/
---

<div class="blog-posts">
    {% for post in site.posts %}
    <article class="post-preview">
        <header class="post-preview-header">
            <h2 class="post-preview-title">
                <a href="{{ post.url | relative_url }}">
                    {% if post.image %}
                    <img class="post-preview-art" src="{{ post.image | relative_url }}" alt="" {% if forloop.first %}fetchpriority="high"{% else %}loading="lazy"{% endif %}>
                    {% endif %}
                    {{ post.title | escape }}
                </a>
            </h2>
            <div class="post-preview-meta">
                <time class="post-preview-date" datetime="{{ post.date | date_to_xmlschema }}">
                    {{ post.date | date: "%B %d, %Y" }}
                </time>
                {% if post.show_reading_time %}
                <span class="post-preview-reading-time">
                    {% include reading-time.html %}
                </span>
                {% endif %}
            </div>
        </header>
        {% if post.description %}
        <div class="post-preview-excerpt">
            <p>{{ post.description | escape }}</p>
        </div>
        {% elsif post.excerpt %}
        <div class="post-preview-excerpt">
            {{ post.excerpt | strip_html | truncate: 200 }}
        </div>
        {% endif %}
        <footer class="post-preview-footer">
            <a href="{{ post.url | relative_url }}" class="read-more-link">Read more →</a>
        </footer>
    </article>
    {% endfor %}
</div>

<div class="blog-rss">
    <p>
        <a href="{{ '/blog/feed.xml' | relative_url }}" class="rss-link">Subscribe to RSS feed</a>
    </p>
    <p>
        <a href="{{ '/blog/atom.xml' | relative_url }}" class="rss-link">Subscribe to Atom feed</a>
    </p>
    
</div>


