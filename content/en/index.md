---
title: HOMURA project
lang: en
---

<p class="lead-name">Human-Overseen Models for Unified Review Automation</p>

# Save time, but don't lower the bar.

Every stage of a systematic review (search design, screening, data extraction) needs specialist training and many hours of work. The HOMURA project is developing a way to conduct systematic reviews with large language models while humans check the work.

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
    <p><a href="sr-data/">Call for systematic review data</a>, <a href="#papers">Papers</a></p>
  </li>
  <li>
    <strong>3. Test with reviewers</strong>
    <p>We test the tools in a randomized controlled trial with people who conduct systematic reviews. We then add the trial data to create a new benchmark.</p>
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

| Stage | Tool | Code and paper |
| --- | --- | --- |
| Search design | [SR Query Builder](https://youkiti.github.io/sr-query-builder-plugin/) | [GitHub](https://github.com/youkiti/sr-query-builder-plugin) |
| Title and abstract screening | [TiAb Review](https://youkiti.github.io/tiab-review-plugin/) | [GitHub](https://github.com/youkiti/tiab-review-plugin), [Paper](https://doi.org/10.48550/arXiv.2604.08602) |
| Data extraction | [SR Data Extraction](https://youkiti.github.io/sr-data-extraction-plugin/) | [GitHub](https://github.com/youkiti/sr-data-extraction-plugin), [Paper](https://doi.org/10.48550/arXiv.2612.27714) |
| PRISMA 2020 check | [PRISMA Checker](https://github.com/youkiti/PRISMA-AI-Share/blob/main/prompts/prisma_checker_prompt.md) (a prompt to paste into an AI assistant) | [GitHub](https://github.com/youkiti/PRISMA-AI-Share), [Paper](https://doi.org/10.1016/j.ijmedinf.2026.106561) |

The first three tools are open source.

### How to use PRISMA Checker

The GPTs version on ChatGPT is no longer available. Paste the public prompt into an AI assistant such as ChatGPT, Claude, or Gemini instead.

1. Open the [prompt page](https://github.com/youkiti/PRISMA-AI-Share/blob/main/prompts/prisma_checker_prompt.md) and copy everything in the box under "Prompt".
2. Start a new chat in your AI assistant, paste the prompt, and send it.
3. In your next message, write `TARGET: main` on the first line, then paste the full text of the review. You can attach the PDF instead if your assistant accepts files.
4. The assistant returns a table with a yes / no decision and a short reason for each PRISMA 2020 item.

Check the abstract separately. Write `TARGET: abstract` on the first line and paste the abstract only.

Treat every decision as a suggestion and verify it yourself. Before you paste an unpublished manuscript, check how your AI assistant handles your data.

<h2 id="papers">Papers</h2>

### Can AI be the second reviewer? (preprint, not peer reviewed)

[Large language models as the second reviewer for de novo systematic reviews](https://doi.org/10.21203/rs.3.rs-12162537/v1) (Research Square, posted 23 December 2026)

We tested replacing the second human reviewer with AI in title and abstract screening.

- In 10 reviews with real decisions from two human reviewers, one human plus AI found all 335 included reports that both humans had judged. The two humans found 314. However, one human plus AI sent 2.3 times as many records to full-text assessment.
- In simulations with 61 reviews, 60 reached the 95% sensitivity target if human and AI errors were independent, and 57 did if the errors were correlated. The criterion we set in advance was at least 59.

Prospective studies still need to test this approach in real reviews.

### Papers on the tools

- [TiAb Review Plugin: A Browser-Based Tool for AI-Assisted Study Selection in Systematic Reviews](https://doi.org/10.48550/arXiv.2604.08602) (arXiv, not peer reviewed)
- [SR Data Extraction Plugin: A Browser-Based Tool for AI-Assisted Data Extraction with Source Highlighting and Human Verification in Systematic Reviews](https://doi.org/10.48550/arXiv.2612.27714) (arXiv, not peer reviewed)
- [Large language models for automated PRISMA 2020 adherence checking](https://doi.org/10.1016/j.ijmedinf.2026.106561) (International Journal of Medical Informatics)

<h2 id="news">News</h2>

- 2026-12-23: [Our paper on AI as the second reviewer is available as a preprint](https://doi.org/10.21203/rs.3.rs-12162537/v1)
- 2026-12-18: [Recruitment for the pilot RCT has closed](pilot-rct/)
- 2026-12-17: [Our paper on SR Data Extraction is available on arXiv](https://doi.org/10.48550/arXiv.2612.27714)
- 2026-12-16: Recruitment for the pilot RCT opened
- {{DATE}}: [We have opened a call for systematic review data](sr-data/)

## Principal investigator and contact

Principal investigator: Yuki Kataoka (Center for Postgraduate Clinical Training and Career Development, Nagoya University Hospital)

Contact: Noriko Suzuki, HOMURA project office (Center for Medical Education, Nagoya University)
suzuki.noriko.s2@f.mail.nagoya-u.ac.jp

---

This project is supported by the Japan Agency for Medical Research and Development (AMED) under grant number 26rea522132h0001.
