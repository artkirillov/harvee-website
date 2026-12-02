---
layout: default
title: "Apple Watch HRV Stress Monitor | Harvee"
description: "Free HRV stress and recovery app for iPhone and Apple Watch. Harvee turns your watch data into clear daily patterns. 2026 Apple Design Award finalist."
permalink: /
canonical_url: "https://harvee.app/"
---

<section class="section section-hero module-1-up-super">
    <div class="section-content">
        <img class="image-chiclet" src="{{ '/images/icon.webp' | relative_url }}" alt="Harvee icon" width="164" height="164" decoding="async" />
        <h1 class="typography-headline">When you understand your body, you stop guessing.</h1>
        <div class="wrapper">
            <p class="typography-intro-elevated">Harvee reads patterns in your Apple Watch data and translates them into plain-language insights. See when stress is building, understand what is driving it, and get practical next steps for sleep, movement, recovery, and calmer days.</p>
            <ul class="home-awards" aria-label="Recognition">
                {% for award in site.app_awards %}
                <li>{{ award }}</li>
                {% endfor %}
                <li>{{ site.app_store_rating_value }} stars on the App Store{% if site.app_store_rating_count != blank %} · {{ site.app_store_rating_count }} ratings{% endif %}</li>
            </ul>
            <picture>
                <source media="(max-width: 800px)" srcset="{{ '/images/main-small.webp' | relative_url }}" />
                <source srcset="{{ '/images/main-large.webp' | relative_url }}" />
                <img class="image-headline" src="{{ '/images/main-large.webp' | relative_url }}" alt="Harvee stress monitoring dashboard" width="1960" height="1336" fetchpriority="high" decoding="async" />
            </picture>
        </div>
    </div>
</section>
<section class="section module-river-base-left">
    <div class="section-content">
        <div class="row-item copy-block large-6 small-12">
            <h2 class="typography-headline">Monitor Your Daily Stress</h2>
            <p class="typography-intro intro">Harvee uses HRV, heart rate, sleep, and activity signals to show how your body is coping right now. You get a clear stress view, plus context that helps you understand why your day feels the way it does.</p>
        </div>
        <div class="row-item large-5 small-12 large-offset-2 small-offset-0">
            <img class="image-example" src="{{ '/images/example-01.webp' | relative_url }}" alt="Harvee stress monitoring interface" width="500" height="1021" loading="lazy" decoding="async">
        </div>
    </div>
</section>
<section class="section module-river-base-left">
    <div class="section-content">
        <div class="row-item copy-block large-6 small-12">
            <h2 class="typography-headline">Get Personalized Recovery Tips</h2>
            <p class="typography-intro intro">When your body needs support, Harvee points you to simple actions that fit your day, like breathing resets, better timing for movement, or earlier wind-down cues. No guilt. Just useful guidance.</p>
        </div>
        <div class="row-item large-5 small-12 large-offset-2 small-offset-0">
            <img class="image-example" src="{{ '/images/example-03.webp' | relative_url }}" alt="Harvee recovery tips interface" width="500" height="1022" loading="lazy" decoding="async">
        </div>
    </div>
</section>
<section class="section module-river-base-left">
    <div class="section-content">
        <div class="row-item copy-block large-6 small-12">
            <h2 class="typography-headline">Track Core Health Habits</h2>
            <p class="typography-intro intro">Track the habits that shape recovery: sleep, activity, daylight, mindfulness, hydration, and more. Harvee connects the dots so you can see what helps your nervous system settle and what keeps it overloaded.</p>
        </div>
        <div class="row-item large-5 small-12 large-offset-2 small-offset-0">
            <img class="image-example" src="{{ '/images/example-02.webp' | relative_url }}" alt="Harvee habit tracking interface" width="500" height="1021" loading="lazy" decoding="async">
        </div>
    </div>
</section>
<section class="section module-river-base-left margin-bottom-40">
    <div class="section-content">
        <div class="row-item copy-block large-6 small-12">
            <h2 class="typography-headline">Discover Stress Patterns & Trends</h2>
            <p class="typography-intro intro">Use weekly and monthly trends to spot your stress hotspots, recovery windows, and repeat triggers. Harvee turns your data into clues you can act on before stress turns into burnout.</p>
        </div>
        <div class="row-item large-5 small-12 large-offset-2 small-offset-0">
            <img class="image-example" src="{{ '/images/example-05.webp' | relative_url }}" alt="Harvee trends and patterns interface" width="500" height="1021" loading="lazy" decoding="async">
        </div>
    </div>
</section>
