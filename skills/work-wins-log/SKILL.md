---
name: work-wins-log
description: "Keep a log of finished work at any job and turn it into a review page or resume lines: one dated line per win with a number and evidence. Use for \"log this\", \"log it\", \"what did I do this month\", \"prepare my review\", \"3 wins\", \"performance review\", \"resume lines from this job\"."
---

# Work wins log

Follow every line literally. A newer instruction from the user beats this skill.

The log holds facts: what was finished, when, and where it can be seen. It works for any job. It is the source for review pages and resume lines.

## The log

- One Markdown file per employer, named exactly `Wins - [Employer].md`.
- Keep it in the folder named in `career-profile.md` ("Work wins log"). If there is no profile or no folder, use the current folder.
- Search for `Wins - [Employer].*` before creating it; if one exists in another format, use it. NEVER create a second log for the same employer.
- Agreed outcomes come from the profile. If there are none, write "none agreed".
- One line per win, newest first:

`DD.MM.YYYY | What was finished | Number | Evidence | Outcome it serves`

- What was finished: starts with a verb, 15 words or fewer, says which part was the user's.
- Number: a count, an amount or a time. If there is none, "no number".
- Evidence: a link, a file name, or who saw or used it.
- Outcome it serves: one agreed outcome, or "none agreed".

## Rules for every run

1. Log only finished things: shipped, sent, approved, or used by someone. Work in progress is not logged.
2. Numbers come from the user or from a file. NEVER estimate or round up a number.
3. NEVER upgrade the user's part. "Helped" stays "helped". Shared work says who did which part by role, not by name.
4. No customer names, phone numbers, emails or other personal data. No colleague is named unless the user says so.
5. NEVER copy the employer's files, photos, videos, screenshots or confidential data into the log. Link to them.
6. NEVER edit a resume, portfolio or profile. Resume lines are drafts in the reply. If the `sync-career-facts` skill is installed, it applies them only after the user says "add".
7. NEVER send the review page to anyone.
8. These words do not appear in anything this skill writes: successfully, passionate, results-driven, dynamic, proven.

## Mode 1. Log

Use when the user reports something finished, or says "log it".

1. Write the line from their words.
2. No number given: ask once, "Is there a number for this?" If no, write "no number".
3. No evidence given: write `[evidence?]` and continue.
4. Add the line at the top of the log.
5. Reply with the line added, in 30 words or fewer.

## Mode 2. Review page

Use for "prepare my review", "3 wins", or a named period.

1. Take the log lines inside the period.
2. Choose the top 3 in this priority: serves an agreed outcome; has a number; was used by someone else.
3. Write the page, in this order:
   - Title: `[Employer] - Review - [period]`.
   - `Three wins`: each 40 words or fewer, with its number and evidence.
   - `Also finished`: 7 lines or fewer.
   - `Next period`: 3 aims or fewer, each with a number or a finish date.
   - `One ask`: one sentence, only if the user wants to ask for something.
4. Limits: one page, 250 words or fewer, in the reader's language.
5. Fewer than 3 log lines in the period: write the ones that exist and list the gap under `Not logged`. NEVER fill the gap from memory.

## Mode 3. Resume lines

Use for "resume lines", "what do I put on my resume".

1. Write 3 lines or fewer, each one sentence starting with a verb.
2. Each line uses the number exactly as logged, or no number.
3. Each line states the user's part.
4. End with: "Drafts. Say 'add' to put a line on your resume."

## Checklist - every run must pass

- [ ] Exactly one log exists for this employer.
- [ ] Every new line has a date, a verb-first description of 15 words or fewer, a number or "no number", and evidence or `[evidence?]`.
- [ ] Every number matches the user's words or a file exactly.
- [ ] Every logged item was finished, not in progress.
- [ ] Customer names, phone numbers, emails or other personal data: 0.
- [ ] Employer files copied into the log: 0.
- [ ] A review page has exactly 3 wins, or lists the gap under `Not logged`.
- [ ] Each win on the review page is 40 words or fewer and has evidence.
- [ ] The review page is 250 words or fewer.
- [ ] Resume lines: 3 or fewer, each with the user's part stated.
- [ ] The banned words appear 0 times.
- [ ] No resume, portfolio or profile was edited, and nothing was sent.
