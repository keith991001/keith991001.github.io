---
layout: default
title: Experiences
permalink: /experiences/
---

# Experiences

<section class="entry-section">
<h2>Education</h2>

<div class="entry">
  <img class="entry-logo" src="{{ '/assets/images/logos/utokyo.png' | relative_url }}" alt="UTokyo" />
  <div class="entry-body">
    <div class="entry-header">
      <span class="entry-title">Master of Engineering, System Innovation</span>
      <span class="entry-date">Oct 2023 – Sep 2025</span>
    </div>
    <div class="entry-meta">The University of Tokyo · Tokyo</div>
  </div>
</div>

<div class="entry">
  <img class="entry-logo" src="{{ '/assets/images/logos/zjgsu.svg' | relative_url }}" alt="ZJGSU" />
  <div class="entry-body">
    <div class="entry-header">
      <span class="entry-title">Bachelor of Management, Electronic Business</span>
      <span class="entry-date">Sep 2018 – Jul 2022</span>
    </div>
    <div class="entry-meta">Zhejiang Gongshang University · Hangzhou</div>
  </div>
</div>
</section>

<section class="entry-section">
<h2>Work</h2>

<div class="entry">
  <img class="entry-logo entry-logo--wordmark" src="{{ '/assets/images/logos/hitachi.png' | relative_url }}" alt="" />
  <div class="entry-body">
    <div class="entry-header">
      <span class="entry-title">Researcher · Hitachi</span>
      <span class="entry-date">Oct 2026 – Present</span>
    </div>
    <div class="entry-meta">Shanghai</div>
  </div>
</div>

<div class="entry">
  <img class="entry-logo" src="{{ '/assets/images/logos/pepabo.png' | relative_url }}" alt="GMO Pepabo" />
  <div class="entry-body">
    <div class="entry-header">
      <span class="entry-title">Software Development Engineer · GMO Pepabo</span>
      <span class="entry-date">Apr – Oct 2026</span>
    </div>
    <div class="entry-meta">Tokyo</div>

    <div class="entry-projects">
      <div class="entry-project">
        <h3 class="entry-project-title">High-Traffic Checkout Redesign</h3>
        <ul class="entry-points">
          <li>Redesigned checkout to reserve stock before payment with timed auto-release, eliminating "paid but out of stock" during flash sales.</li>
          <li>Owned the core implementation of this cross-service change (cart / API / shared-contract repo), resolving DB lock contention under burst load; shipped to production.</li>
        </ul>
      </div>

      <div class="entry-project">
        <h3 class="entry-project-title">Credit Card Payment System (fincode)</h3>
        <ul class="entry-points">
          <li>Built end-to-end card payment (saved-card management with 3D Secure, subscription billing, actionable error messaging) and standardized failure handling across 27 API clients, locked in with a VCR record/replay test suite.</li>
          <li>Fixed a production bug blocking card deletion after a subscription was cancelled, by scoping the guard to pending charges after verifying existing orders were unaffected.</li>
        </ul>
      </div>
    </div>
  </div>
</div>

<div class="entry">
  <img class="entry-logo" src="{{ '/assets/images/logos/quollio.png' | relative_url }}" alt="Quollio" />
  <div class="entry-body">
    <div class="entry-header">
      <span class="entry-title">Data Scientist Intern · Quollio Technologies</span>
      <span class="entry-date">Jul – Nov 2024</span>
    </div>
    <div class="entry-meta">Tokyo</div>
    <ul class="entry-points">
      <li>Designed a metadata-based table similarity algorithm using column names, data types, and tag embeddings for structural comparison across heterogeneous data sources.</li>
      <li>Built a graph-based data network in Neo4j for lineage tracking, semantic clustering, and data discovery.</li>
      <li>Integrated graph structures with LLMs (OpenAI API) for natural language to SQL query generation.</li>
      <li>Collaborated with engineers and product managers in an agile startup environment.</li>
    </ul>
  </div>
</div>
</section>

<section class="entry-section">
<h2>Publications &amp; Awards</h2>

<div class="entry">
  <div class="entry-body">
    <div class="entry-header">
      <span class="entry-title">
        <a href="https://ieeexplore.ieee.org/document/11402338" target="_blank" rel="noopener noreferrer">SHAP Distance: An Explainability-Aware Metric for Evaluating the Semantic Fidelity of Synthetic Tabular Data</a>
      </span>
      <span class="entry-date">2025</span>
    </div>
    <div class="entry-meta">IEEE International Conference on Big Data</div>
  </div>
</div>

<div class="entry">
  <div class="entry-body">
    <div class="entry-header">
      <span class="entry-title">
        <a href="https://ceur-ws.org/Vol-4085/paper34.pdf" target="_blank" rel="noopener noreferrer">KGSynX: Knowledge Graph and Explainable Feedback Guided LLMs for Synthetic Tabular Data Generation</a>
      </span>
      <span class="entry-date">2025</span>
    </div>
    <div class="entry-meta">International Semantic Web Conference (ISWC)</div>
  </div>
</div>

<div class="entry">
  <div class="entry-body">
    <div class="entry-header">
      <span class="entry-title">Synthetic Data Generation Using GANs and LLM with Knowledge Graph</span>
      <span class="entry-date">2025</span>
    </div>
    <div class="entry-meta">JSAI Annual Conference</div>
  </div>
</div>

<div class="entry">
  <div class="entry-body">
    <div class="entry-header">
      <span class="entry-title">Grand Prize, 6th TOME R&amp;D Inc. Young Researcher Paper Award</span>
      <span class="entry-date">2025</span>
    </div>
  </div>
</div>

<div class="entry">
  <div class="entry-body">
    <div class="entry-header">
      <span class="entry-title">Data Fusion Strategies in Object Detection</span>
      <span class="entry-date">2024</span>
    </div>
    <div class="entry-meta">JSAI Annual Conference</div>
  </div>
</div>
</section>
