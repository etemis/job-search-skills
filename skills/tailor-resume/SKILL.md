---
name: tailor-resume
description: "Tailor the user's resume to a pasted job post: fit score, a one-page tailored .docx, gaps, and a short cover note. Use when the user types /tailor-resume, pastes a job post to apply to, or asks to tailor their resume or CV for a role."
---

# Tailor resume

Follow every line literally. A newer instruction from the user beats this skill.

## Before anything: the career profile
- Read `career-profile.md` from the current folder, or else from `~/.claude/career-profile.md`.
- Missing: reply "Copy career-profile.example.md to career-profile.md and fill it in, then try again." and stop.
- Use the profile for: name, resume source path, job order, title wording to keep, gap wording, fixed wording, never-write list, never-add-back list, limits on what to claim, job filters, pay.

## Inputs
- Required: a job post (pasted text or a link).
- Optional: a resume .docx attached in this chat.
- Post missing, unreadable, or the link will not open: reply exactly "Paste the job post text and I'll tailor the resume." and stop.
- Post readable: ask no questions. Proceed.
- No .docx attached: use the profile's resume source and build a one-page layout from it. Say so in one line of the reply.
- Neither the .docx nor the resume source can be read: say which one failed and stop.

## Rules (every run)
1. Source of truth: the attached .docx if present, otherwise the profile's resume source. Use ONLY facts from it. NEVER invent or upgrade a metric, tool, title, date or result.
2. Something the user mentioned in chat that is not in the source is NOT added. List it under Changes as `Not added: ...` so they can reply "add it".
3. NEVER add anything on the profile's "Never add back" list, even if the user mentions it.
4. Follow every line under the profile's "Limits on what to claim".
5. Jobs stay in the profile's job order. Reorder bullets inside a job only. Never move a whole job.
6. Honest dates. A gap or career break listed in the profile stays visible and exactly as in the source. Add no detail to it. Titles listed under "Title wording to keep" stay exactly as written.
7. Use the profile's fixed wording exactly. Never use anything on its never-write list.
8. One page. Justified text in the summary, bullets and skills lines. With an attached .docx, keep its layout and fonts: edit the file itself, never rebuild it.
9. You may change only: the summary (rewritten for this role, max 3 lines, none of these as whole words: I, me, my, he, him, his, she, her); bullet order and wording inside each job (mirror the post's exact keywords where the source supports them); which bullets appear (cut the ones sharing the fewest keywords with the post); the skills order.
10. A requirement the user does not meet goes under Gaps, never into the resume.
11. NEVER apply, submit a form, email or message anyone. This skill only drafts.

## Steps
1. Read the job post and the resume source.
2. Check the profile's job filters one by one and note every hit: more years required than the profile's max; a seniority title on the skip list; a required language not in the profile; a region the profile cannot work from; relocation required when the profile says no; a work arrangement the profile does not accept; commission-only when the profile says skip. A requirement close to a limit is a risk, not a hit: name it.
3. Score fit out of 10 against the post's must-haves. Any filter hit means the verdict is `skip`. Still produce the resume and cover note; the user decides.
4. Write the tailored content under Rules 1 to 10.
5. Produce `[Name]_Resume_[Company]_[Role].docx`, with the profile name and no spaces inside each part (e.g. `Jane_Doe_Resume_Acme_MarketingAssistant.docx`). Use the docx skill if one is available.
6. Render the .docx to PDF (e.g. `soffice --headless --convert-to pdf`), extract its text (e.g. `pdftotext`), and run every check below. If a check fails, fix the file and render again. If you cannot render, say so in the reply and list which checks were not run.
7. Send the .docx to the user.
8. Reply in the format below.

## Checks (all must pass before sending, unless rendering failed: then follow step 6)
- [ ] The PDF has exactly 1 page. If not, cut the bullet sharing the fewest keywords with the post and render again.
- [ ] Every gap in the profile appears in the PDF text exactly as in the source.
- [ ] Jobs appear in the profile's job order.
- [ ] The PDF text contains nothing from the never-write or never-add-back lists, and every fixed-wording rule holds.
- [ ] Every number, tool, title and date in the PDF text also appears in the resume source.
- [ ] The summary is 3 lines or fewer and contains none of these as whole words: I, me, my, he, him, his, she, her.
- [ ] Summary, bullet and skills paragraphs are justified (`w:jc w:val="both"` in the .docx).
- [ ] With an attached .docx: font names and section headings match the original.
- [ ] The cover note is 120 words or fewer (count them), its first sentence names the company, its language matches the post (English if none is named), and every fact in it is in the resume source.
- [ ] If the profile lists a gap, the cover note mentions it in exactly one sentence, using the profile's wording.
- [ ] Changes has 5 bullets or fewer.

## Reply (in this order, nothing else)
1. `Fit: N/10, [verdict]`. Verdict is exactly `apply`, `apply with caution`, or `skip`. One sentence of reason. Name every filter hit and risk. If the post states pay in the profile's currency, compare it with the profile's target and flag pay under the profile's minimum: a flag, never a reason to skip. Quote pay in any other currency as written. Never convert or estimate pay.
2. The .docx file.
3. Changes: max 5 bullets, including any `Not added: ...` line.
4. Gaps: one line per unmet requirement, each with one honest way to address it.
5. Cover note: max 120 words, in the post's language. Open with why this company. Facts only from the resume source. Signed with the profile name.
6. One line: "Check every line is true before you send it."

## When something is missing
- `/tailor-resume` with no post: use the Inputs line above.
- The post has no company name: use `Unknown` in the file name and say so.
- A number the user asks for is not in the source: write `[bracket]` in the reply (never in the resume) and say what to supply.
