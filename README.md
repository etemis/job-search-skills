# job-search-skills

Four Claude Code skills for job hunting. They draft; you decide and you send.

| Skill | What it does |
|---|---|
| `tailor-resume` | Paste a job post. Get a fit score, a one-page resume tailored to it, your gaps, and a short cover note. |
| `interview-prep` | Give a role. Get the risks an interviewer will probe, a numbered question-and-answer list from your real resume, a printable PDF, or a mock interview. |
| `sync-career-facts` | Change one fact (add, remove, reword) and update it everywhere it lives: resume source, resume file, portfolio, profile text. |
| `work-wins-log` | Log finished work as you go, then turn the log into a review page or resume lines. |

## Setup

1. Install the plugin in Claude Code:
   ```
   /plugin marketplace add etemis/job-search-skills
   /plugin install job-search@job-search-skills
   ```
   To try a local copy instead, use the folder path: `/plugin marketplace add C:\path\to\job-search-skills`.
2. Copy `career-profile.example.md` to `career-profile.md` in the folder you work in (or in `~/.claude/`) and fill it in. Every skill reads it.
3. Keep your resume source file at the path you wrote in the profile.

`career-profile.md` holds personal data. It is in `.gitignore`; do not commit or share it.

## How the skills stay honest

- They use only facts from your resume source and what you type in chat. They never invent or round up a number, tool, title, date or result.
- Anything they don't know becomes a `[bracket]` for you to fill.
- They never apply to jobs, submit forms, send emails or messages, post, or publish anything.
- In interview prep, laws, regulations, market pay and company facts not read in the job post are marked "verify before the interview".

## Disclaimer

These skills are provided "as is", without warranty of any kind (see `LICENSE`). They are writing aids, not career, legal, financial, tax or immigration advice. AI output can be wrong. You are responsible for checking that every resume line, cover note and interview answer is true and accurate before you use it, and for anything you send or submit. Do not put other people's personal data or your employer's confidential material into these tools.

This project is not affiliated with or endorsed by Anthropic or any employer, job board or other company.

## License

[MIT License](LICENSE). Anyone may use, copy, change, share, and sell these skills, as long as the copyright notice stays with them. The skills come with no warranty.
