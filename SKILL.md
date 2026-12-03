---
name: jobright-job-board
description: Navigate Jobright's job board to search roles, configure and verify filters, review results, and inspect original employer postings. Use when someone asks to find or explore jobs on Jobright; this skill does not apply to jobs or maintain an application tracker.
---

# Jobright job-board navigation

Use the available browser-control tool to help the user search and inspect jobs in their Jobright account. Treat Jobright results as leads: verify relevant details on the original employer or applicant-tracking-system posting before presenting a role as current or eligible.

## Start from the user's request

- Ask for missing search criteria only when they materially affect the search, such as role/title, location, work arrangement, seniority, or a required constraint. Otherwise use the criteria already given.
- Inspect the current browser tabs and reuse an appropriate Jobright tab. Avoid opening duplicate tabs or disturbing unrelated tabs and unfinished forms.
- If Jobright requires sign-in and the user is not signed in, stop and ask them to complete sign-in in the browser. Do not ask for their password or use a password manager.

## Search and filters

- Search using Jobright's global “Search by title or company” field and submit the search; typing alone may not run it. Confirm the resulting URL is a `/jobs/search` page and that `value` and `searchType` match the requested query (title searches commonly use `searchType=job_title`).
- Configure filters through the visible controls when possible. After each meaningful change, confirm the selected value in the interface and, when the page encodes it, in the URL. Never claim a filter is active based only on the results it happens to show.
- Keep distinct search modes separate when their filters differ (for example, remote and a specific local area). Record the criteria actually applied for each result set.
- For a remote-only pass, use Jobright's work-arrangement control (the observed “Remote anywhere in the US” selection used `workModel=2`). Confirm the visible selection and URL. This filter does not establish that a particular employer accepts applicants from the user's location; verify that on the employer posting.
- For a local-area pass, set a specific supported city and radius in Jobright's location control. The URL may encode this as a JSON `locations` parameter, for example a city object with `type`, `city`, and `radiusRange`. Verify the decoded city and radius in the URL and the selected location in the interface. Do not hardcode a city or radius; use the user's requested area.
- Jobright search URLs may also include `isH1BOnly`, `excludeStaffingAgency`, `excludeSecurityClearance`, `excludeUsCitizen`, `jobTaxonomyList`, `recommendationPreference`, `refresh`, `position`, and `sortCondition`. Set only the filters the user requested or confirmed, then verify their current values; never copy another user's URL wholesale.
- If Jobright cannot express a requested criterion, describe the exact limitation and continue only if the user’s remaining criteria still support a useful search. Do not silently broaden or substitute the requested location, work model, or exclusions.
- When a result card does not open, retry once. If it still fails, take a fresh browser snapshot with URL details enabled (`urls=true` where supported), find the matching result's `/jobs/info/<id>` URL, and navigate to it in the same search tab. From the detail page, use its “Original Job Post” link to reach the employer source. Do not repeatedly click a failing card or navigate away from the assigned search tab to guess URLs.

## Review results efficiently

- Review results in batches. For each promising role, capture the employer, title, displayed location and work arrangement, seniority or experience, and Jobright detail link. Ignore Jobright's match score as a substitute for checking the user's stated requirements.
- Screen out clear mismatches from the result summary before opening details. For plausible matches, inspect the detail page and follow its original-posting link.
- Verify on the employer or ATS page that the role is open, the location and work arrangement match, and the application destination belongs to the stated employer or its ATS. Mark anything that cannot be verified as unknown; do not infer it from Jobright's summary.
- Present concise findings with the criteria checked, the source link, and any unresolved uncertainty. Do not describe an unverified role as a confirmed match.

## Pagination and resume point

- Scroll the Jobright results container to load additional results when needed; ordinary viewport scrolling may trigger pagination even when no pagination button is visible. After each load, verify that the URL's `position` value advanced or that a genuinely new result batch appeared before treating it as new. Snapshot the newly loaded batch after confirming the advance.
- Keep track of the query, active filters, last reviewed result or position, and any roles still awaiting employer verification. On interruption, inspect the live page and resume from the first unreviewed result rather than rescanning or assuming prior state persisted.
- Call the search exhausted only after a final load attempt produces no further position advance or new results. A previously seen `position` value or reaching the bottom of the current viewport alone does not establish exhaustion.

## Scope

- This skill covers Jobright search, browsing, and posting verification. It does not authorize creating accounts, submitting applications, changing application status, or filling employer forms. If the user asks for those actions, follow the applicable application workflow and its authorization requirements.
- Use only facts visible on the job pages or supplied by the user. Keep the report focused on the requested search; do not create a separate application list or persistent tracking system unless the user asks for one.
