---
permalink: /
title: " "
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

Hustle with Purpose. Turn Ambition into Action and Execution.
======
I'm a professor and entrepreneur who leads with passion and purpose. I believe that every problem presents an opportunity to learn, innovate, and create meaningful change.

I created this platform to be a one-stop resource for curious minds, aspiring engineers, entrepreneurs, and lifelong learners. Whether you're here to learn something new, explore an idea, solve a challenging problem, or build something meaningful, you're in the right place.

Recent News
======
## News

{% for post in site.posts limit: 5 %}
  {% include news-card.html %}
{% endfor %}

<p style="text-align: right; margin-top: 15px;">
  <a href="{{ '/news/' | relative_url }}">
    <strong>View all news &rarr;</strong>
  </a>
</p>
