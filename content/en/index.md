---
title: HOMURA project
lang: en
---

<p class="lead-name">Human-Overseen Models for Unified Review Automation</p>

# Systematic reviews supported by AI and checked by humans

Every stage of a systematic review (search design, screening, data extraction) needs specialist training and many hours of work. The HOMURA project uses large language models to help people without that training start a sound systematic review. We do not hand the review over to AI. We make visible where AI was used and what humans checked.

## The project at a glance

<ol class="steps" role="list">
  <li>
    <strong>1. Build the tools</strong>
    <p>We develop tools that support search design, screening, data extraction and other stages.</p>
    <p><a href="#tools">List of tools</a></p>
  </li>
  <li>
    <strong>2. Measure performance</strong>
    <p>We build a benchmark from records of past systematic reviews and measure how the tools perform.</p>
    <p><a href="sr-data/">Call for systematic review data</a></p>
  </li>
  <li>
    <strong>3. Test with reviewers</strong>
    <p>We test the tools in a randomized controlled trial with people who conduct systematic reviews.</p>
    <p><a href="pilot-rct/">Pilot RCT</a></p>
  </li>
</ol>

## What we are working on now

<div class="cards">
  <section class="card">
    <p class="badge badge-open">{{STATUS}}</p>
    <h3>Buying systematic review data</h3>
    <p>We buy records of past systematic reviews from researchers. They become the benchmark that measures how the tools perform.</p>
    <dl>
      <dt>Eligible</dt><dd>Published reviews completed before 7 September 2026 (other conditions apply)</dd>
      <dt>Payment</dt><dd>JPY 15,000 per review (up to 100 reviews in total)</dd>
      <dt>Release</dt><dd>Protocols and screening, extraction and risk of bias data planned for release under CC BY 4.0</dd>
    </dl>
    <p class="card-link"><a href="sr-data/">See the conditions and how to apply</a></p>
  </section>
  <section class="card">
    <p class="badge">Recruitment closed</p>
    <h3>Pilot RCT</h3>
    <p>A randomized controlled trial compares one reviewer working with AI against two reviewers working without AI.</p>
    <dl>
      <dt>Participants</dt><dd>10 people with systematic review experience</dd>
      <dt>Dates</dt><dd>12 to 14 February 2027 (workshop in Osaka, Japan)</dd>
      <dt>Measures</dt><dd>Working time, accuracy, and whether the trial can be run as planned</dd>
      <dt>Registration</dt><dd><a href="https://clinicaltrials.gov/study/NCT07997041">NCT07997041</a></dd>
    </dl>
    <p class="card-link"><a href="pilot-rct/">See the trial overview</a></p>
  </section>
</div>

<h2 id="tools">Tools</h2>

| Stage | Tool |
| --- | --- |
| Search design | [SR Query Builder](https://github.com/youkiti/sr-query-builder-plugin) |
| Title and abstract screening | [TiAb Review](https://github.com/youkiti/tiab-review-plugin) |
| Data extraction | [SR Data Extraction](https://youkiti.github.io/sr-data-extraction-plugin/) |
| PRISMA 2020 check | [PRISMA Checker](https://chatgpt.com/g/g-690d3c3487988191ac6a4870545c4bd3-prisma-checker-gpts) (runs on ChatGPT) |

The first three tools are open source.

## News

- 2026-12-18: [Recruitment for the pilot RCT has closed](pilot-rct/)
- 2026-12-16: Recruitment for the pilot RCT opened
- {{DATE}}: [We have opened a call for systematic review data](sr-data/)

## Principal investigator and contact

Principal investigator: Yuki Kataoka (Center for Postgraduate Clinical Training and Career Development, Nagoya University Hospital)

Contact: Noriko Suzuki, HOMURA project office (Center for Medical Education, Nagoya University)
suzuki.noriko.s2@f.mail.nagoya-u.ac.jp

---

This project is supported by the Japan Agency for Medical Research and Development (AMED) under grant number 26rea522132h0001.
