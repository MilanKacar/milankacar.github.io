---
layout: page
title: About me
permalink: /about/
---

<p class="lede">
I'm Milan, an AI and software engineer based in Vienna. I've been building software for <span id="experienceYears"></span> years, mostly in e-commerce and fintech. I studied geodesy and later computer science at Graz University of Technology, and I still like problems that sit between mathematics and engineering.
</p>

I work as an AI Engineer and Software Engineer at *Niceshops GmbH* and *Gateway Ventures GmbH*. I grew up in Mrkonjić Grad in the Republic of Srpska (Bosnia and Herzegovina), where I went to a high school focused on mathematics, logic and physics.

<div class="feature">
  <span class="feature-tag">Free online book</span>
  <h2>Statistics for AI</h2>
  <p>I wrote down the statistics behind modern AI, starting from what a probability is and ending with transformers, diffusion models and how large models are trained and served. Every chapter explains the idea in plain words first, then builds the formulas and works them through with real numbers. It has interactive diagrams, small simulations you can play with, a quiz after each chapter and a bank of 828 interview-style probability problems.</p>
  <p>It is free, runs in your browser, works on a phone and remembers where you stopped if you let it.</p>
  <p class="feature-actions">
    <a class="button primary" href="https://milankacar.github.io/ai-statistics/">Read the book</a>
    <a class="button" href="https://milankacar.github.io/ai-statistics/problems.html">Try the problems</a>
  </p>
</div>

<script>
  // Years of professional experience, counted from 2018
  const startYear = 2018;
  document.getElementById("experienceYears").textContent = new Date().getFullYear() - startYear;
</script>

## About this blog

I write about software, AI and whatever I'm learning at the moment: LeetCode walkthroughs, model architectures, finance and a few book reviews. The chart shows how my posts split by topic.

<canvas id="radialChart" width="400" height="400"></canvas>

Most posts are about software development, and I expect that to stay true. We'll see where it goes.

*Visits so far, according to Google Analytics: <span id="activeUsers"></span>*

---

## Technical skills

<div class="skills">
  <div class="skill-group">
    <h3>Core</h3>
    <p>
      <span class="chip">Python</span>
      <span class="chip">C / C++</span>
      <span class="chip">Rust</span>
      <span class="chip">Go</span>
      <span class="chip">JavaScript</span>
      <span class="chip">R</span>
      <span class="chip">PostgreSQL</span>
      <span class="chip">MySQL</span>
      <span class="chip">Google Cloud</span>
      <span class="chip">Cloud computing</span>
      <span class="chip">Docker</span>
      <span class="chip">Linux</span>
      <span class="chip">Apache Spark</span>
      <span class="chip">Data structures and algorithms</span>
    </p>
  </div>
  <div class="skill-group">
    <h3>Geodesy and navigation</h3>
    <p>
      <span class="chip">GIS</span>
      <span class="chip">GNSS and signal processing</span>
      <span class="chip">Navigation</span>
    </p>
  </div>
  <div class="skill-group">
    <h3>Comfortable</h3>
    <p><span class="chip">PHP</span></p>
  </div>
  <div class="skill-group">
    <h3>Working knowledge</h3>
    <p>
      <span class="chip">Java</span>
      <span class="chip">Scala</span>
    </p>
  </div>
</div>

---

## Work experience

<div class="timeline">

<div class="job" markdown="1">
### AI Engineer and Data Scientist
**Niceshops GmbH**, Vienna · Jan 2021 to present

- Financial analysis and cloud computing
- Machine learning for demand forecasting and dynamic pricing
- Teaching and research work

This role overlaps with my time as a Data Engineer and Team Lead.
</div>

<div class="job" markdown="1">
### Software Engineer and Team Lead
**Gateway Ventures GmbH**, Vienna · Aug 2023 to present

- Startup valuation models and pitch deck analysis
- Data mining, and building and running a data lake
- Leading the data scraping projects

This role overlaps with my work as a Data Scientist and Data Engineer.
</div>

<div class="job" markdown="1">
### Teaching Assistant
**TU Graz**, Graz · Mar 2021 to Jan 2022

- Integrated navigation
- Sensor fusion
- Indoor navigation

Done alongside my software engineering job at the university.
</div>

<div class="job" markdown="1">
### Software Engineer
**TU Graz**, Graz · Sep 2019 to Jan 2022

- Software architecture and data analysis
- Project management and machine learning forecasts
- Testing and automation for electric vehicles

Done alongside the teaching assistant role.
</div>

</div>

---

## Education

<div class="timeline">

<div class="job" markdown="1">
### Master's in Computer Science
**Graz University of Technology** · 2022 to 2024
</div>

<div class="job" markdown="1">
### Master's in Geodesy
**Graz University of Technology** · 2019 to 2024
</div>

<div class="job" markdown="1">
### BSc in Geomatics Engineering
**Graz University of Technology** · 2015 to 2019
</div>

</div>

---

## Selected projects

Projects marked *TL* are ones I led.

<div class="project-grid">

<div class="project" markdown="1">
**Stock price predictor** (AI)

Machine learning models that forecast price moves of indices such as the S&P 500, Dow Jones and DAX.
</div>

<div class="project" markdown="1">
**Lotto number predictor** (Python)

A statistical look at historical draws, to see whether any pattern is there at all.
</div>

<div class="project" markdown="1">
**Scientific paper miner, SPaRC** (C++)

A search engine built for finding scientific papers quickly.
</div>

<div class="project" markdown="1">
**Pollen tree detector** (AI, image detection)

Finds and identifies trees in satellite images, so seasonal pollen spread in cities can be predicted.
</div>

<div class="project" markdown="1">
**Signal processing projects** (Python)

GNSS signal encoding and decoding, protection against spoofing, and time-series analysis.
</div>

<div class="project" markdown="1">
**Gravity anomaly maps** (Python, physics)

Gravity maps of the Earth built from GRACE satellite data, useful for climate and environmental studies.
</div>

<div class="project" markdown="1">
**Kalman and particle filters** (Python, statistics)

State estimation and sensor fusion for indoor navigation.
</div>

<div class="project" markdown="1">
**Dynamic pricing and competitor price crawler** (Python, web crawling)

Pricing strategies backed by crawlers that collect competitor prices.
</div>

<div class="project" markdown="1">
**Demand prediction** (AI)

A one-year demand forecast per product that accounts for seasonality and public holidays, to support inventory decisions.
</div>

<div class="project" markdown="1">
**Tinder for investors** (AI, TL)

A platform that matches investors with startups, so startups can bring their challenges and get help in return for equity.
</div>

<div class="project" markdown="1">
**Data lake on GCP** (TL)

Pipedrive, Mixpanel, Google Analytics and backend data brought together in one place for business decisions.
</div>

<div class="project" markdown="1">
**Pitch deck analyzer** (AI, TL)

Reads startup pitch decks, pulls out the relevant facts and checks them against the investors' search criteria.
</div>

<div class="project" markdown="1">
**Startup value estimator** (machine learning, TL)

Estimates a startup's value from submitted data and decides whether it meets the investment criteria.
</div>

</div>

---

## Languages

<div class="skills">
  <div class="skill-group">
    <p>
      <span class="chip">Serbian, Croatian, Bosnian: native</span>
      <span class="chip">English: fluent</span>
      <span class="chip">German: fluent</span>
      <span class="chip">Russian: basic</span>
    </p>
  </div>
</div>

---

## Contact

- Email: [milankacar@live.com](mailto:milankacar@live.com)
- LinkedIn: [linkedin.com/in/milan-kacar](https://linkedin.com/in/milan-kacar)
- CV: [milankacar.github.io/CV](https://milankacar.github.io/CV)
- Book: [Statistics for AI](https://milankacar.github.io/ai-statistics/)

If you want to talk about a project, or you found a mistake in the book, write to me.

---

## Outside of work

- **Fitness:** I train regularly and care about staying healthy.
- **Trading:** I enjoy market analysis and trying out strategies.
