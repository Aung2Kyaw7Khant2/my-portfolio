---
name: portfolio-content
description: Content and structure rules for Aung Kyaw Khant's developer portfolio — what sections exist, in what order, and how to write every piece of copy from his real background (fullstack/backend developer, Rangsit University, OCR/AI automation projects). Use this skill whenever writing, structuring, editing, or reviewing ANY content about Aung — portfolio pages or sections, bios, About/Experience/Projects copy, hero headlines, project descriptions, site maps, LinkedIn summaries, or SEO text. Apply it even for small asks like "write my about section", "describe this project", "what should go on my homepage", or when building his portfolio site together with the portfolio-design-system skill.
---

# Aung Kyaw Khant — Portfolio Content & Structure

This skill defines what goes on Aung's portfolio and how it's written. All
facts (jobs, dates, projects, links, education, skills) live in
`references/profile-data.md` — **read that file before writing any content**
and never invent facts, dates, employers, or metrics that aren't in it.
If a needed fact is missing, leave a clearly marked `[TODO: …]` placeholder
rather than guessing.

## Positioning

One sentence that everything supports: **Aung is a fullstack developer with
a backend core who ships AI-powered automation — OCR pipelines, document
systems, and AI integrations that turn messy real-world workflows into
working software.**

Lead with the backend/AI-automation identity; the AR and travel-planner
projects show range, not the headline. Real production experience
(the finance automation platform at an accounting firm) outranks
academic credentials in emphasis, though his 3.83 GPA is worth surfacing.

## Voice

- First person ("I build…"), confident but factual. No buzzword inflation
  ("passionate", "ninja", "guru"), no self-deprecation.
- Short sentences. Concrete nouns: name the tech, the problem, the result.
- Quantify when the data supports it; otherwise describe the outcome plainly
  ("reduced manual verification") without inventing numbers.
- Recruiters skim — front-load every sentence with the thing that matters.

## Site structure

Single-page portfolio with anchor navigation, in this exact order:

1. **Hero** — name, headline, one-line value proposition, primary CTA
   (View projects) + secondary (GitHub), links to LinkedIn/email.
2. **About** — 2–3 short paragraphs: current status (recent ICT graduate,
   Rangsit University, based in Thailand), what he builds, what he's looking
   for. May include a compact "currently" line (open to backend/fullstack roles).
3. **Skills** — grouped, not one flat list: Languages / Backend & Data /
   Frontend & Mobile / Tools & Platforms. Keep to skills actually evidenced
   by projects or work; order groups by the positioning (backend first).
4. **Experience** — reverse-chronological work entries (internship first),
   3–4 bullets each following the bullet formula below.
5. **Projects** — the centerpiece. Featured tier: AI-Driven Financial
   Automation System (flagship), WTMailflow, Next Thai. Secondary tier:
   Eco Mart, Imagine AR, AR Fantasy Book. Every card: name, one-line hook,
   2–3 sentence description, tech tags, live/demo link when one exists.
6. **Education & Certificates** — education compact (degree, school, GPA,
   dates); certificates as a short list with the hackathon placement most
   prominent.
7. **Contact** — one inviting line + email CTA + GitHub/LinkedIn. No contact
   form unless asked.

Sections may be trimmed for a shorter build, but never reordered so that
projects fall below education, and the hero always states what he does
within the first line.

## Writing formulas

**Hero headline**: identity + differentiator, ≤ 12 words.
Good: "Fullstack developer building AI-powered automation for real-world workflows."
Avoid listing technologies in the headline — tech belongs in tags.

**Project description** (cards and case pages): problem → what he built →
tech → proof.
Example (flagship): "Accounting teams were processing Thai bank statements
and invoices by hand. I built the backend for a finance automation platform —
OCR pipelines, document numbering, PromptPay QR invoicing, and an AI
assistant with context memory. Node.js, Express, MySQL, Gemini. Deployed in
production at an accounting firm."

**Experience bullet**: verb + what + tech + outcome.
Good: "Built OCR workflows for invoices and Thai bank statements using
third-party OCR APIs and Tesseract.js, reducing manual verification."
Weak: "Worked on OCR features." / "Responsible for backend development."

**Tech tags**: canonical spellings — Node.js, Express, MySQL, React,
Python, Flutter, Docker, Tesseract.js, Google Gemini, LINE API. 3–6 tags
per project, most relevant first.

## SEO / metadata

Title: `Aung Kyaw Khant — Fullstack & Backend Developer`.
Description (~150 chars): backend + AI automation + OCR + based in
Thailand. Use his real name in headings at least twice on the page.

## Working with the design system

When building actual pages, pair this skill with **portfolio-design-system**
(this skill decides *what* is said and *where*; that one decides *how it
looks*). Content details that touch design: section eyebrows are numbered
(`01 // ABOUT` … `05 // CONTACT`), dates and tech tags render in the mono
face, and the hero name is the page's single gradient moment.
