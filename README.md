# Match score for student job search

A working prototype of one feature I'd like on the student side of Handshake: a match percentage on every job, with the reasons behind it and ways to raise it.

This is a student project with made-up data. It isn't an official Handshake product and it doesn't connect to Handshake.

**Live link:** https://schnowske.github.io/handshake-feature/

## What it does

- Shows a match % on every job card and job page
- Adds a "Best match" sort and a match score filter
- Explains each score: what the resume covers, what's missing, and how many points each missing skill is worth
- Updates every score and re-sorts the list when the student says "I have this"

**Try it:** open Data Analyst Intern (Tamarack Outfitters), click "See why and raise it", then click "I have this" next to SQL. Then click "Tailor resume for this job" to see SQL carried over.

## How it fits with what Handshake already has

**"What they're looking for."** Lower on a job page, Handshake says whether your profile meets the basic qualifications an employer filled in, such as school year. You have to open the job and scroll to see it, and it's based on your profile, not your resume. Match score looks at skills on the resume and shows up in the list, before you open anything. My version keeps the Handshake section, and flags a school year mismatch in the match panel.

**Tailor resume.** This compares a resume with one posting in a chat and helps rewrite it. That helps once a student has picked a job. Match score helps with the step before: deciding which jobs are worth opening.

Match score and Tailor resume connect here. The match panel has a "Tailor resume for this job" button, and the popup carries over what the score found: skills the student says they have but hasn't put on the resume, and skills still missing.

## How to run it

Open `index.html` in a browser. There's nothing to install or build.

## How the score works

Required skills are worth 3 points and preferred skills are worth 1. The score is points earned divided by points possible. It measures overlap with the listing, not the chance of being hired.

## AI tools and my rules for working with an agent

I used Claude as an advisor and a builder. The idea and first sketch were mine. Claude looked for problems with the idea, checked whether Handshake already had it, wrote the code and tested it.

My rules:

- I start with my own idea, not by asking AI for one.
- I have AI look for holes in the idea before anything gets built.
- I review the live page against the real site and send back what doesn't match.

## One AI output I kept, changed or threw out

**Changed:** the lower half of the job page. The first version matched Handshake at the top, but once I scrolled down on the live page, the job description looked nothing like the real one. I took screenshots of each section on Handshake and had Claude rebuild it to match. The score only makes sense if it feels like part of the real page, so a page that fell apart halfway down wasn't good enough.

## One choice in the code

The scoring lives in its own small functions (`scoreJob` and `gainFrom`) that know nothing about the page. The job cards, sorting, filter and tips all call the same functions, so they can't disagree. The "+19" on a button is found by re-running the real score with that skill added.

I used a weighted score instead of machine learning because a student can see exactly where the number comes from. A model that predicts hiring would also need outcome data I don't have.

## Assumptions

- Skills have already been pulled out of the resume and the listings. Here they're typed in by hand.
- Required skills matter three times as much as preferred ones. That's a starting guess, not a tested value.
- Students answer "I have this" honestly. A real version should ask where they used the skill.
- School year is flagged but not scored, since it's a yes or no rule and not a skill.
- Matching compares skill names only. It doesn't judge how strong someone is at each one.
- Other parts of the page, such as Apply, are shown for context and don't work here. The Tailor resume popup is a mock that stops before the chat.

## Credits

Font: Schibsted Grotesk (SIL Open Font License). Handshake uses Noi Grotesk, a commercial font I don't have a license for, so I picked a close open-source match and adjusted its spacing and weight. Icons: Lucide (ISC License), plus a few drawn for this page.
