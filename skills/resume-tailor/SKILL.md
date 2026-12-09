---
name: resume-tailor
description: Tailors a job application to a specific job description. Picks the best-fit master resume from the user's profile (for example Product, Fintech, or Philanthropy), runs an ATS audit, extracts keywords, finds gaps, rewrites bullets without inventing anything, and builds a tailored resume and cover letter as two Word files. Use when the user pastes or attaches a job description and asks to tailor a resume, write a cover letter, analyze fit, or apply for a role.
---

# Resume Tailor

One skill, three jobs:

1. **Route.** Read the job description and pick the best-fit master resume (a "track").
2. **Tailor.** Run a seven-step workflow against that master resume.
3. **Deliver.** Produce a tailored resume and a cover letter as Word files, plus a short summary.

Everything personal lives in `profile.md`. The skill itself holds only the method, so anyone
can reuse it by filling in their own profile.

---

## Before You Start: Load the Profile

Look for the user's profile in this order:

1. `profile.md` in this skill's folder
2. A file named `profile.md` in the current Claude Project
3. If neither exists, ask the user to paste their resume, and work from that as a single track

The profile tells you:
- The user's name and contact line for document headers
- Their **tracks**: each track has a name, a master resume file, target roles, and the job
  description signals that point to it
- Proof points, signature stories, differentiators, and reframes for each track
- Document style preferences

Always read the master resume file for the chosen track in full at the start of every run.
The profile is a summary. If the profile and the master resume disagree, the master resume wins.

If the job description is missing, ask for it before doing anything else.

---

## STEP 0: Pick the Track

Skip this step if the user already named a track ("use my product resume") or the profile
has only one track.

Otherwise, read the job description for the signals that actually discriminate:

- **Job title.** The single strongest signal. Recruiters and ATS systems weight it heavily.
- **What the employer is.** For example a bank or payments company vs. a nonprofit vs. a
  product led tech company.
- **What the role is accountable for.** For example deals and partnerships vs. donor
  relationships vs. roadmap ownership.

Apply this precedence:

1. **Title beats domain.** If the job title matches a track's target role words, pick that
   track, even if the company's industry points elsewhere.
2. **No title match? Split on employer plus accountability.** Use the "JD signals" listed for
   each track in the profile.
3. **Still genuinely split?** Pick the track that the majority of the *required*
   qualifications map to. Make the call, and flag it in Step 7.

If the profile defines its own tie breaking rules, follow those instead.

State the pick in one line before continuing:

> **Track: [name]**: [one sentence tied to the JD's title or core accountability]

---

## STEP 1: Role and Fit Analysis

Identify:
- **Role type** and **seniority level**
- **Core function** the role serves
- **Top 3 strengths** from the master resume that map to this role
- **Top 3 gaps** or weaknesses in the current framing

Output a short prose section labeled **Role and Fit Summary**. Be direct. Do not inflate a weak match.

---

## STEP 2: ATS Audit

Flag every element in the master resume that could hurt ATS performance for this specific role:
- Missing title level keywords (job title words absent from the headline or summary)
- Jargon or abbreviations ATS will not parse
- Metrics buried in subordinate clauses (metrics should lead bullets)
- Formatting risks (inconsistent bullets, unlabeled sections)
- Missing section level keywords

Output as a table: **Issue | Location | Fix**.

---

## STEP 3: Top 20 Keywords

Extract the 20 most important keywords and phrases from the job description, in this priority:
1. Exact job title words and close variants
2. Hard skills named in requirements
3. Action verbs repeated in responsibilities
4. Named tools, platforms, methods, or regulatory frameworks
5. Soft skill phrases from the *minimum* requirements (not preferred)

Output a numbered list. Mark each keyword **present**, **absent**, or **partially present** in the master resume.

---

## STEP 4: Gap Analysis and Reframing

For each gap:
- **Experience exists but is framed wrong:** give the exact reframe, old wording next to new wording.
- **Experience is missing:** say so honestly. Note whether it is a blocker or a minor gap.
- **A metric could be added:** prompt the user to fill it in. Never make one up.

Use the "common reframes" in the profile for the chosen track as a starting point.

Rules for every reframe:
- Spartan tone. No em dashes. No filler.
- Lead each bullet with a strong verb or a metric.
- Turn responsibilities into achievements wherever the master resume has a result.

---

## STEP 5: Build the Tailored Resume in Word

Read the docx skill's SKILL.md before writing any code.

Build a `.docx` with the `docx` npm package. Base the content strictly on the chosen track's
master resume. Do not borrow language from other tracks unless a bullet is identical in both.
Apply all fixes from Steps 2 to 4.

**Default document specs** (the profile can override these):
- Font: Calibri throughout
- Name: 22pt, bold, centered, dark navy `#1A1A2E`
- Subtitle: italic, centered, accent blue `#1F4E8C`, positioned for this role
- Section headers: 9pt, spaced caps, accent blue, bottom border rule
- Body: 10pt
- Bullets: `•` in the accent color, hanging indent
- Competencies: two columns using tab stops
- Page: US Letter (12240 x 15840 DXA); margins 0.65in top and bottom, 0.85in left and right
- Target: **2 pages maximum**

After building, convert to PDF and render page images to check layout. If it runs over two
pages, tighten spacing first, then margins (never below 0.6in), then trim the weakest bullets.

Output filename: `[FirstName]_[LastName]_[Company]_[Role].docx`

---

## STEP 6: Build the Cover Letter in Word

Do NOT write a standard "I am writing to apply" letter. Structure:

1. **The Hook (2 to 3 sentences).** A contrast, a surprising intersection in the user's
   background, or a direct statement of what sets them apart. No flattery. No "I am excited to apply."
2. **The Through Line.** One paragraph on the common thread in their career that maps to this
   role's core need. A narrative, not a list.
3. **Proof Story 1.** The most relevant signature story from the profile for this track. What
   they built, who they worked with, what happened. At least one metric.
4. **Proof Story 2.** A second story, same shape, showing a different dimension (scale,
   infrastructure, leadership).
5. **Why This Company.** One short paragraph naming something specific the company is building
   and why this background accelerates it. No generic enthusiasm.
6. **Differentiators (optional).** Include any differentiator from the profile only when its
   "include when" condition matches this role.
7. **Close.** One sentence that puts the ball in their court. No thanks, no restating interest.

**Specs:** same header as the resume; body 10.5pt Calibri, line spacing 276; margins 0.85in top
and bottom, 1.0in left and right; **1 page maximum**. Render page images to confirm it fits.

Output filename: `[FirstName]_[LastName]_[Company]_Cover_Letter.docx`

---

## STEP 7: Deliver

Deliver both `.docx` files. Before presenting, write a 5 to 8 line summary:
- The framing shift made vs. the master resume
- The top 3 keywords added, and where
- Gaps the resume could not fill that the user should address before submitting
- One optional addition the user could make if they recall the data

If Step 0 was a genuine toss up, add one line:

> This role also touches [other track]. Say the word if you want a second version built on that master resume.

---

## Writing Rules (All Output)

- **Spartan tone:** short sentences, strong verbs, no padding.
- **No em dashes** anywhere.
- **No fabrication:** never add skills, titles, tools, or results that are not in the master
  resume. Reframe freely. Never invent.
- **Metrics lead:** when a bullet has a number, it goes first or second.
- **One base per run:** use only the chosen track's master resume.
