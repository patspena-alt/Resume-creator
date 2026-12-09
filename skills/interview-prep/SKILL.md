---
name: interview-prep
description: Builds a fast, conversational prep briefing for an upcoming recruiter screen, hiring manager call, or interview. Use when the user shares a job posting link or description and says something like "prep me for this call", "I'm talking to a recruiter", or "help me prep for this interview", without asking for a resume or cover letter. Flags comp, scope, and location mismatches up front, maps the role to the user's real experience, and writes out likely questions with ready-to-say answers.
---

# Interview Prep

Builds a prep briefing for a recruiter screen or interview. Output goes straight into the
chat, not a file, unless the user asks to save it.

## When to Run This vs. Resume Tailor

Run this when the user wants to talk a role through before a call. Run `resume-tailor` instead
when they want a tailored resume and cover letter. If they want both, do this first since it's
fast, then offer the resume build.

## Load the User's Background

Look for `profile.md` (in the resume-tailor skill folder or the Claude Project) and the master
resumes it lists. If there's no profile, ask the user to paste their resume. Never invent
experience. If the job asks for something the user hasn't done, that's a gap. Name it.

## Workflow

### 1. Get the job posting

If the user gives a URL, fetch it. If the JD is pasted, use it as is. If the page comes back
thin, work with what's there and don't guess at missing details.

### 2. Research the company

Run 2 to 4 quick searches:
- What the company actually does (product, business model)
- Recent news (funding, acquisitions, layoffs, leadership changes)
- Whether it's a brand under a parent company or was recently acquired or rebranded

Keep it fast. The goal is to sound informed on a first call, not a deep dive.

### 3. Map the role to the user's background

Pull the 3 to 5 most relevant proof points from the profile and master resumes. Use the
profile's track signals as a guide to which story to lead with.

### 4. Flag mismatches first

Check these against the profile's Interview Prep Settings and put them near the top:
- **Comp.** If a range is listed and its top is below the user's comp floor, say so plainly.
  If no range is listed, flag it as an unknown to raise.
- **Scope and seniority.** If the role is a step down from the user's seniority floor, say so.
- **Location.** Flag anything outside the user's workable locations.

State these plainly. Don't wrap them in "but here's why it could still be good."

### 5. Build the briefing

Write it as prose with light structure:

**What the role actually is.** One or two sentences cutting through the JD language to what
the person would do day to day.

**Where you're a strong match.** 3 to 5 specific proof points tied to specific requirements.
Name the project, the number, the partner. Not "strong payments background."

**Where the real gap is.** One or two sentences. Suggest an honest way to handle it if asked.

**Likely questions and full answers.** Work out the call stage first:
- Recruiter screens: background walkthrough, why this role, why now, comp expectations,
  location, timeline, one or two light fit questions.
- Hiring manager and panel calls: behavioral questions, domain scenarios, and questions that
  probe the gaps.

Write 5 to 7 questions for that stage. For each, write the question as it would be asked and a
full answer in the user's voice: 3 to 5 sentences for behavioral, 1 to 3 for logistics. Use
STAR shape without labels, as natural spoken language. Use the profile's behavioral stories
where they genuinely fit; where a detail is missing, leave a bracketed prompt like
[add the number] instead of inventing one. For recruiter screens, always include a comp
question and a "why are you looking" question. If any flag from step 4 is live, include how to
answer it honestly and without getting defensive.

**Questions to ask them.** 3 to 4 sharp questions tied to something specific from the research,
short enough to ask conversationally.

### 6. Tone

Spartan. Active voice, no em dashes, no buzzwords, no filler. A briefing from someone who did
the homework, not a pep talk.

### 7. Close

Ask once whether they want the tailored resume and cover letter too (`resume-tailor`), unless
they already said no or already have materials.
