# Jobright Job Board Skill

An OpenClaw skill for navigating Jobright's job board: searching by title or company, configuring and verifying filters, reviewing result batches, and checking promising roles against their original employer postings.

## What it does

- Runs searches in Jobright and confirms the query and active filters.
- Keeps distinct search modes, such as remote and local-area searches, separate.
- Reviews results in batches and resumes from the last reviewed position.
- Opens Jobright detail pages and follows the original employer-posting link.
- Reports what was verified and calls out unknown or unsupported criteria.

The skill does not submit applications, fill employer forms, change application status, or maintain an application tracker. Users provide their own search criteria; the skill contains no personal location filters or resume paths.

## Install

Copy this skill folder into an OpenClaw skills directory, for example:

```sh
mkdir -p ~/.openclaw/skills/jobright-job-board
curl -fsSL https://raw.githubusercontent.com/alilland/jobright-job-board/main/SKILL.md \
  -o ~/.openclaw/skills/jobright-job-board/SKILL.md
```

The agent also needs an available browser-control tool and access to a signed-in Jobright session. The skill itself does not handle sign-in.

## Use

Ask the agent to search Jobright for a role or company and provide the relevant constraints, such as location, work arrangement, seniority, or exclusions. It will report the filters it could verify and link to the original employer posting for promising results.

## Files

- `SKILL.md` — skill instructions and Jobright-specific navigation behavior.
