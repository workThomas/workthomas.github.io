---
layout: work-thomas-home
permalink: /
title: "Work Thomas"
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<section class="wt-expertise">

  <div class="wt-expertise-header">
    <h2>What I Bring to the Table.</h2>

    <p>
      Technical expertise, strategic thinking, and entrepreneurial
      execution across engineering and business.
    </p>
  </div>

  <div class="wt-expertise-grid">

    <article class="wt-expertise-card">
      <i class="fas fa-code" aria-hidden="true"></i>
      <h3>Software Engineering.</h3>
      <p>
        Designing and developing software solutions that solve
        complex technical and business problems.
      </p>
    </article>

    <article class="wt-expertise-card">
      <i class="fas fa-bolt" aria-hidden="true"></i>
      <h3>Power Systems Engineering.</h3>
      <p>
        Engineering reliable, intelligent, and decentralized
        energy systems for the evolving power grid.
      </p>
    </article>

    <article class="wt-expertise-card">
      <i class="fas fa-compass" aria-hidden="true"></i>
      <h3>Technology Strategy.</h3>
      <p>
        Connecting technical capabilities with business
        objectives, innovation, and strategic decision-making.
      </p>
    </article>

    <article class="wt-expertise-card">
      <i class="fas fa-chart-line" aria-hidden="true"></i>
      <h3>Venture Development.</h3>
      <p>
        Advising early-stage technology founders on strategy,
        technical direction, and execution.
      </p>
    </article>

  </div>

</section>s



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
