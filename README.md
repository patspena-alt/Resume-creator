# Resume Creator

Claude skills that pick my best-aligned resume for a specific job description, rewrite it for
ATS, and build a tailored resume and cover letter ready to submit. A second skill preps me for
the recruiter or interview call.

I built these for my own job search. They're shared as templates, so you
can swap in your own resumes and reuse them.

## How It Works

```mermaid
flowchart LR
    JD[Job description] --> R{Pick the track}
    R -->|Product title| P[Product master resume]
    R -->|Payments or fintech| F[Fintech master resume]
    R -->|Nonprofit or giving| H[Philanthropy master resume]
    P --> W[Seven step tailoring workflow]
    F --> W
    H --> W
    W --> D1[Tailored resume .docx]
    W --> D2[Cover letter .docx]
```

The tracks above are mine. Yours can be anything, and you can have one or ten.

### The seven step workflow

| Step | What happens |
|---|---|
| 0. Route | Reads the job title, employer, and accountabilities to pick the best master resume |
| 1. Fit | Top 3 strengths and top 3 gaps, stated honestly |
| 2. ATS audit | Missing title keywords, jargon ATS can't parse, buried metrics |
| 3. Keywords | Top 20 keywords from the JD, marked present, partial, or absent |
| 4. Reframe | Old vs. new wording side by side. Never invents experience |
| 5. Resume | Builds a 2 page Word resume and checks the layout |
| 6. Cover letter | Hook, through line, two proof stories, why this company. Never "I am excited to apply" |
| 7. Deliver | Both files plus a summary of what changed and what's still missing |

## What's Inside

```
skills/
  resume-tailor/
    SKILL.md        the method: routing plus the seven step workflow
    profile.md      blank template for your tracks, stories, and settings
  interview-prep/
    SKILL.md        call prep: flags, proof points, likely questions with answers
examples/
  profile-example.md   a filled-in profile for a fictional person
```

## Use It Yourself

1. Download this repo.
2. Fill in `skills/resume-tailor/profile.md` with your own tracks and stories
   (see `examples/profile-example.md`). **Keep your filled-in copy private.**
3. Add your master resumes (PDF or DOCX) to a Claude Project, or next to `profile.md`.
4. Zip each folder under `skills/` and upload it in Claude under Customize > Skills.
5. Paste a job description and say "tailor my resume for this."

## Design Choices

- **Method and data are separate.** The skills hold no personal details. Everything about you
  lives in one profile file, which makes them reusable and keeps your data out of public repos.
- **Honesty over polish.** Every step is told to flag gaps and ask for missing numbers instead
  of making them up.
- **Routing before writing.** A good resume for the wrong track still loses, so choosing the
  base resume is its own step.

## About

Built by Pats Pena, product leader working across payments, marketplaces, and social impact.
[LinkedIn](https://www.linkedin.com/in/patspena/)

Licensed under MIT. Use it, change it, share it.
