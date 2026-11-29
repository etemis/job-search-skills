---
name: interview-prep
description: "Build interview prep for one role: risks, a numbered question-and-answer list from the user's real resume, then a PDF or a mock interview on request. Use for \"help me prepare for an interview\", \"questions and answers I can practice\", \"mock interview\", \"grill me\"."
---

# Interview prep

Follow every line literally. A newer instruction from the user beats this skill.

## Before anything: the career profile
- Read `career-profile.md` from the current folder, or else from `~/.claude/career-profile.md`.
- Missing: reply "Copy career-profile.example.md to career-profile.md and fill it in, then try again." and stop.

## Inputs
- Required: the role. Best is the job post (pasted text or a link). Minimum is company plus job title.
- Resume source: a .docx attached in this chat, otherwise the profile's resume source.
- No role given: reply exactly "Which role and company? Paste the job post if you have it." and stop.
- Title but no post: continue, and make the first line of the reply "No job post: questions are generic for this title."
- Resume source cannot be read: say so and stop.

## Rules (every run)
1. Answers use only the resume source, the profile and what the user typed in this chat. NEVER invent a number, tool, employer detail or story.
2. A detail you do not have is written as `[bracket: what to fill in]`. Never guess it.
3. The written question-and-answer list comes first. No roleplay and no mock question until the user writes "mock", "mock interview", "roleplay" or "grill me".
4. Use the resume's exact wording for facts and the profile's fixed wording. Never use anything on the never-write list. Follow the profile's "Limits on what to claim".
5. Gap answer (only if the profile lists a gap): built only from the profile's gap sentence, plus the current role if there is one. Add no other detail. Never ask the user why.
6. Laws, regulations, market pay and company facts you did not read in the post are marked "verify before the interview".
7. Salary answer: state the profile's target pay. NEVER state the profile's minimum; that number is for choosing jobs, not for the interviewer. If the role pays in another currency, write `[bracket: your number]`.
8. Never apply, email or message anyone.
9. Length: each answer is 200 words or fewer (about 90 seconds spoken). The gap answer is 65 words or fewer.

## Steps
1. Read the post and the resume source.
2. Risks: list 3 to 5 things this interviewer will probe. One line each. Each points to a line in the post or the resume (a gap, a tool the post names that the resume lacks, a short contract, a requirement not met).
3. Write the question-and-answer list, numbered 1 to n, between 15 and 25 questions, in four parts:
   - Opening and background: "Tell me about yourself", the gap question (if the profile lists a gap), and "Why this role and company".
   - Experience stories: one per resume bullet that matches the post. Each answer has four labelled parts: Situation, Task, Action, Result. No result in the resume: `[bracket: result]`.
   - Role-specific: one question per must-have in the post. For a must-have the user lacks, the answer states the gap in one sentence plus one action they are taking or will take, in `[brackets]` if they have not said.
   - Closing: salary, "Where do you see yourself in two years", and three questions the user can ask them.
4. End the reply with two lines: `Brackets to fill: N (questions x, y, z)` and `Say "PDF" for a printable file or "mock" to practice.`
5. On "PDF": build `[Company]_[Role]_Interview_Prep_v[N].pdf` (underscores for spaces, e.g. `Acme_Customer_Support_Specialist`). N starts at 1 and goes up by 1 for each revision in this chat. If a file with that name already exists, raise N until the name is free; never overwrite. Use the pdf skill if available. Send it to the user.
6. On a mock interview request: play the interviewer. One question per turn. Start with the gap question if there is one, unless the user names another. After each answer reply with exactly: (a) What worked: one line. (b) Change: max 3 lines, quoting their words. (c) Tighter version: their answer rewritten using only their facts. (d) The next question. On "stop", list the 3 answers to practice most.
7. When the user supplies bracket details: rewrite only those answers, keep the numbering, and if a PDF exists build the next version.

## Checks (all must pass before sending)
- [ ] The question-and-answer list was sent before any roleplay turn.
- [ ] Question numbers run 1 to n with no gaps and no repeats.
- [ ] Every "practice question x" reference points to the right question after any insert.
- [ ] Every number in the answers appears in the resume source, the profile, or the user's messages in this chat.
- [ ] The `Brackets to fill: N` line is present and N equals the number of bracket placeholders.
- [ ] No answer breaks a fixed-wording rule or uses a never-write item.
- [ ] The profile's minimum pay appears nowhere.
- [ ] Every law, regulation or market-pay statement carries "verify before the interview".
- [ ] Each answer is 200 words or fewer; the gap answer is 65 or fewer (count them).
- [ ] PDF only: the file name matches the pattern, no earlier file was overwritten, the file opens, and its question count equals the list's.

## Reply format (first run)
1. Risks (3 to 5 lines).
2. The numbered question-and-answer list in its four parts.
3. The two closing lines from step 4.
Nothing else: no resume critique, no mock question.
