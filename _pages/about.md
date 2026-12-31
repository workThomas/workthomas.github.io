---
layout: work-thomas-home
permalink: /
title: "Work Thomas"
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

Hustle with Purpose. Turn Ambition into Action and Execution.
======
I'm a professor and entrepreneur who leads with passion and purpose. I bring over a decade of combined engineering experience across software engineering and power systems engineering. Today, I lead Marsan & Co. and advise three pre-seed technology founders on turning innovative ideas into commercially viable ventures.

I created this platform to be a one-stop resource for clients, aspiring engineers, entrepreneurs, and lifelong learners. Whether you're here to learn something new, explore an idea, solve a challenging problem, or build something meaningful, you're in the right place.

<!-- Impact at a Glance Section -->

<section style="margin: 40px 0;">

  <h2 style="
    text-align: center;
    font-size: 1.8em;
    margin-bottom: 30px;
  ">
    Impact at a Glance
  </h2>

  <div style="
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 180px), 1fr));
    gap: 18px;
  ">

    <!-- Card 1: Engineering Experience -->

  <div style="
    background: rgba(128, 128, 128, 0.06);
    border-top: 5px solid #FF624F;
    border-radius: 10px;
    padding: 25px 15px;
    text-align: center;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.07);
  ">

  <div style="font-size: 2.8em; font-weight: 800;">
      10+
    </div>

  <h3 style="margin: 10px 0 20px;">
      Years of Experience
    </h3>

  <p style="font-size: 0.95em; margin: 0;">
      Combined experience in engineering,
      technology, and innovation.
    </p>

  </div>

  <!-- Card 2: Founders Advised -->

  <div style="
    background: rgba(128, 128, 128, 0.06);
    border-top: 5px solid #FF624F;
    border-radius: 10px;
    padding: 25px 15px;
    text-align: center;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.07);
  ">

    <div style="font-size: 2.8em; font-weight: 800;">
      3
    </div>

  <h3 style="margin: 10px 0 20px;">
        Technology Founders
  </h3>

  <p style="font-size: 0.95em; margin: 0;">
        Advising pre-seed ventures on strategy
        and commercialization.
   </p>

  </div>

  <!-- Card 3: Engineering Disciplines -->

  <div style="
      background: rgba(128, 128, 128, 0.06);
      border-top: 5px solid #FF624F;
      border-radius: 10px;
      padding: 25px 15px;
      text-align: center;
      box-shadow: 0 4px 15px rgba(0, 0, 0, 0.07);
  ">

   <div style="font-size: 2.8em; font-weight: 800;">
        2
  </div>

   <h3 style="margin: 10px 0 20px;">
        Engineering Disciplines
   </h3>

  <p style="font-size: 0.95em; margin: 0;">
        Expertise spanning software engineering
        and power systems.
  </p>
   </div>
  </div>
</section>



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
