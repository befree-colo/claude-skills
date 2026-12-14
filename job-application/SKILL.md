---
name: "job-application"
description: "Use when the user shares a job posting link to apply for: checks fit, creates a Jira ticket under a weekly epic, and builds a tailored two-page Google Docs resume from their portfolio content repo."
---

# Job application workflow

The user gives a job posting link. Work through these steps in order. Tell them what you're doing in one line at the start, and keep the final reply short.

## 0. Load settings

All personal settings live in `config.yaml` next to this file (copy `config.example.yaml` to create it; it is git-ignored). Read it first. Below, `config.<key>` refers to a value in that file. If `config.yaml` is missing, stop and ask the user for the values in `config.example.yaml`.

Look these up at runtime rather than storing them:

- **Jira cloudId:** `getAccessibleAtlassianResources`, matching `config.jira.site`.
- **User's Jira accountId:** `atlassianUserInfo`.
- **Resumes folder:** use `config.drive.resumes_folder_id` if set; otherwise search Drive for a folder named `config.drive.resumes_folder_name`.

## 1. Read the posting

- Try WebFetch first. Many boards (Workday, governmentjobs.com/NEOGOV, Greenhouse with JS) come back incomplete; if so, open the page in a browser and read the snapshot.
- Capture: company, exact title, req/job ID, locations and remote/hybrid terms, pay range, posted and closing dates, how to apply (portal vs. external link), required materials (cover letter? one upload box?), responsibilities, required and preferred qualifications.
- Note the real application link when the posting points elsewhere (for example a state portal that sends you to the employer's Workday).

## 2. Check for duplicates

- Jira: `project = <config.jira.project> AND text ~ "<Company>" ORDER BY created DESC`.
- Drive: search the resumes folder for titles containing the company.
- If a ticket or resume looks like the same role (same title and pay, reposted under a new ID, etc.), **stop and ask** whether to reuse the old ticket or create a new one linked to it. Show what matches and what differs.

## 3. Fit verdict

Give a short verdict before creating anything, using `config.fit`.

- **Out of scope:** any employment type in `config.fit.out_of_scope` (for example part-time, adjunct/teaching, contract or temporary). Say it's out of scope and stop.
- **Location:** fits if remote within `config.fit.remote_country`, or hybrid/on-site in one of `config.fit.local_areas`. Anything else fails.
- **Level:** fits for titles in `config.fit.levels`. Anything below the lowest listed level fails.
- **Salary:** fails if the top of the posted base range is under `config.fit.min_base_salary_top`. No range posted means unknown, not a failure; say so.

If every criterion passes or is unknown, state the verdict in one or two lines and continue. If any fails, **stop and ask**, listing which criteria failed and why.

## 4. Source of truth: portfolio content repo

All resume facts come from the user's content repo (`config.content.repo`):

```bash
GIT_LFS_SKIP_SMUDGE=1 git clone --depth 1 https://github.com/<config.content.repo> /home/claude/<config.content.repo>
```

Read `config.content.path` (for example `profile.md`, `roles/*.md`, `achievements/*.md`, `case-studies/*.md`, `patents/*.md`, `skills.yaml`); the repo's README there explains the fields.

- Use only facts, numbers and dates found there, or ones the user confirms in the chat.
- Count patents from `patents/`; take dates and titles from `roles/`.
- Respect `skills.yaml` proficiency: don't present a skill rated 1–2 as a strength.
- If an older resume or Jira note has a fact that isn't in the repo, don't use it unless the user confirms it. Either way, list it under **Content gaps** in the ticket so it can be added to the repo.

## 5. Create the Jira ticket

- Project `config.jira.project`, type **Story**, parent: **this week's epic** (see below).
- Assignee: the user (accountId from `atlassianUserInfo`). Always set it at creation; an unassigned story drops out of "assigned to me" views.

### This week's epic

Applications are grouped by week (Sunday to Saturday, in `config.timezone`). Use the week that contains today's date.

- Find it: `project = <config.jira.project> AND issuetype = Epic AND "Start date" = "<Sunday, YYYY-MM-DD>"`. If one matches, use it as the parent.
- If none exists, create it first, matching earlier weekly epics:
  - Type **Epic**, assignee the user, priority Medium.
  - Summary: `Apply for jobs - Week of <Mon> <d>-<d>, <YYYY>` within one month (`Apply for jobs - Week of Dec 6-12, 2026`), or `Apply for jobs - Week of <Mon> <d> - <Mon> <d>, <YYYY>` across months (`Apply for jobs - Week of Nov 29 - Dec 5, 2026`).
  - Description: `Job applications for the week of Sun <Mon> <d> - Sat <Mon> <d>, <YYYY>` followed by ` (<config.jira.weekly_epic_purpose>).` when that value is set, otherwise `.`
  - Start date (`config.jira.start_date_field`) = the Sunday; due date = the Saturday.
- Never move existing stories between weekly epics unless the user asks: each story belongs to the week it was created.

### The story

- Summary: `Apply for job at <Company> for <Title>`.
- Priority High if the posting closes within 7 days; otherwise leave the default.
- Leave the status as **To Do**; never transition it.
- Description (markdown), in this order:
  1. Logistics: closing date (bold if soon), req ID, locations and remote terms, pay, contact, and how to apply.
  2. One paragraph on the company and role, in your own words.
  3. Requirements and preferred qualifications, condensed.
  4. **Fit verdict:** the result of step 3.
  5. **Fit:** where the user matches, citing specific achievements. **Gaps:** where they don't.
  6. Links: job posting, apply link if different, resume (added in step 7), related tickets.
  7. `## Tasks` checklist: Custom resume, Review resume, Cover letter (required) or Cover letter (optional), Review cover letter (only if required), Apply (add "by <date>" when there's a deadline).

## 6. Build the resume

Read the `anthropic-skills:google-workspace` skill and its Docs reference before editing.

- **Template:** copy the most recently modified `<PROJECT>-… – Resume` doc in the resumes folder (it carries the current styling). Copy it into the same folder.
- **Name:** `<ticket key> – <config.resume.full_name> – <Company> <Title> – Resume` (en dashes).
- **Rewrite the content** from step 4 for this posting: headline, summary, bullets ordered and titled to echo the posting's language, and skills relevant to the role. Keep dates, titles and employers exact.
- **Editing:** `replaceAllText` needs no revision guard. Bold lead-ins are separate text runs, so replace the bold title and the body text separately or the whole bullet turns bold. To remove a bullet, read the doc for indexes and use `deleteContentRange` with `requiredRevisionId`.
- **Exactly `config.resume.pages` pages:** export to PDF (`download_file_content` with `application/pdf`), check the page count with `pdfinfo`, and render the pages to look at them.
  - Too long: cut words or low-value bullets. Never shrink fonts, margins or spacing; body text stays 11–12 pt.
  - No heading left alone at the bottom of a page: set `keepWithNext` on the heading and its date line.
  - Re-export and re-check after every change.

## 7. Update the ticket

- Add the resume link to the links list.
- Tick **Custom resume** with a note: date, which template was copied, page count.
- Expand **Review resume** with: what changed (headline, summary angle, renamed bullets, cuts made to fit); **Check:** any wording that is your framing rather than a fact from the repo; **Gaps:** posting requirements the user doesn't meet; **Content gaps:** facts used or found that aren't in the content repo yet.

## Cover letters

Don't draft one unless the user asks. If the posting requires one, mark the task "(required)" and mention it in the final reply.

## Final reply

A few short lines: the ticket key and its weekly epic (say if you created the epic), the linked resume doc, the deadline and any required materials, the fit verdict, and one question or next step if there is a real one. Don't recap the steps.
