---
name: sync-career-facts
description: "Apply one change to the user's career facts everywhere they live: resume source, general resume file, portfolio page, profile text. Use for \"update my resume\", \"remove this bullet from all my resumes\", \"add my new job to my portfolio\", \"make everything match\"."
---

# Sync career facts

Follow every line literally. A newer instruction from the user beats this skill.

Career facts live in several places. A change made in one and not the others is the failure this skill prevents.

## Before anything: the career profile
- Read `career-profile.md` from the current folder, or else from `~/.claude/career-profile.md`.
- Missing: reply "Copy career-profile.example.md to career-profile.md and fill it in, then try again." and stop.
- The places to keep in sync are the ones under "Where your career facts live". Ignore any marked "none".

## Inputs
- Required: the change, in the user's words: a line to add, remove or reword.
- Optional: the general resume .docx attached in this chat; the portfolio file.
- The change is not stated exactly: reply "What exactly should change? Give me the line to add, remove or reword." and stop.
- An addition needs a number the user did not give: write `[bracket]`, ask once, and stop until they answer.
- The resume source cannot be read: say so and stop.

## Rules (every run)
1. Change only what the user named. Do not improve other lines.
2. An addition needs an explicit word: "add", "put it on", "include". A mention is not approval.
3. New facts come only from the user's messages in this chat. NEVER invent or round a number.
4. A removal removes the fact everywhere, including any summary sentence or skills entry that depends on it.
5. Jobs stay in the profile's job order. A gap entry is never edited unless the user names it.
6. The profile's fixed wording stays. Never use a never-write item.
7. Publish no employer photo, video, screenshot or confidential material unless the user says the employer approved it.
8. Edit local files only. NEVER deploy a site, post to a profile, email or message anyone. Profile text is pasted by the user.

## Steps
1. Read the resume source.
2. Write the change as `old -> new` lines. For a removal, list every sentence in the summary, bullets and skills that depends on the removed fact, and mark each for removal or rewording.
3. Update the resume source. Read it again and confirm the new wording is present and the old wording is gone.
4. General resume file: if a .docx is attached or at the profile's path, edit it in place (same fonts, colours, layout). Otherwise build one from the resume source with the docx skill if available. Name it `[Name]_Resume_General.docx` and render a matching `.pdf`. Confirm the PDF has 1 page. If it has 2, say which line to cut; do not cut it yourself. Send both files.
5. Portfolio: if the profile gives a portfolio file, replace only the affected text, keep the design, and check it at phone width. Tell the user the file is ready to upload themselves. If none, mark the row "Needs you: send the portfolio file".
6. Profile text: write paste-ready text for each affected section (headline, about, experience entry, skills). Mark the row "Needs you: paste".
7. Any "Other" place in the profile: give the replacement lines and mark the row "Needs you".
8. Tailored resumes sent earlier in this chat that contain the old wording: list their file names. The user decides whether to redo them.
9. Reply in the format below.

## Checks (all must pass before replying)
- [ ] The resume source, read again after writing, has the new wording and zero occurrences of the old wording.
- [ ] The general resume PDF has exactly 1 page, or the reply says which line to cut.
- [ ] The PDF text shows zero occurrences of the old wording.
- [ ] Every number in the new wording was typed by the user in this chat or was already in the resume source.
- [ ] Jobs are still in order and any gap entry is unchanged.
- [ ] The sync table has one row for each place in the profile.
- [ ] Nothing was deployed, posted, emailed or messaged.

## Reply format (in this order, nothing else)
1. Changed: the `old -> new` lines.
2. Files: the .docx and .pdf, and the portfolio file if edited.
3. Sync table with columns: Place | Old wording found (yes/no) | Status (Done / Needs you: ...).
4. One question at most: the missing number, if any.
