# Supplier Onboarding SOP

A plain, ready-to-adapt procedure for onboarding a new supplier, with a checklist and a Claude Code setup that runs it with you. It is for finance, accounts payable and procurement teams who want every supplier set up the same way, with the evidence on file.

Every step is tool-neutral except one: the company check (step 3) uses LightRay, which checks companies in 160+ countries and 27 languages: filings, owners, directors, charges, court cases and press.

Your first company is free. Then Platinum, for 30 days.

## What is in the kit

| File | What it does |
|---|---|
| `SOP.md` | The procedure: 11 steps from request to periodic review, with roles and approval thresholds to set to your own policy. |
| `CHECKLIST.md` | One page per supplier, step by step, with space for evidence. Print it or keep it in your files. |
| `CLAUDE.md` | Teaches Claude Code to run the procedure with you: collect the details, run the company check, list the points to verify, draft the supplier emails and the approval note. |
| `LICENSE` | MIT. Copy it, change it, use it at work. |

You can use `SOP.md` and `CHECKLIST.md` on their own, without Claude or LightRay.

## Setup for Claude Code

One command adds the connector:

```bash
claude mcp add --transport http lightray https://app.lightray.ai/mcp
```

Then start Claude Code in this folder, run `/mcp`, choose `lightray` and sign in with your email address. LightRay sends a link and a six-digit code; use either one. To have the connector in every project, add `--scope user` to the command.

## Three example prompts

1. Start a new supplier:

   > New supplier: Calverly Ridge Packaging, Inc., Columbus, Ohio. Requested by the plant manager for corrugated boxes, about USD 60,000 a year. Open a file and take me through the SOP.

2. Run the company check:

   > Run step 3 for Calverly Ridge Packaging, Inc. The supplier says its directors are the two names in file.md. Show me what matches and what does not.

3. Close it out:

   > Draft the approval note for Calverly Ridge Packaging, Inc. and list anything still open on the checklist.

## What Claude does and does not do

Claude prepares the records and the words: the file, the comparison against the supplier's own details, the points to verify, the emails to the supplier and the approval note. People approve the supplier, confirm the bank details by phone and set the supplier up in the payment system. `CLAUDE.md` tells Claude never to do those itself.

## The company check in short

- `check_company` checks a company by name, with its city or country. A stored recent report comes back at once; otherwise a new report starts and the answer says when it will be ready. If several companies match, Claude asks you which one.
- `get_report` shows progress, then the ready report: its date, main point, points to verify, findings, next steps and its link.
- `list_reports` lists your recent reports.
- `ask_report`, where your connector lists it, answers one question about a ready report with the report's own lines.

A new report uses one company from your free company or from Platinum. Checking the same company again, reading a report, listing reports and asking questions use none. LightRay checks companies, not people.

Where a report is silent on something, the file says "Not shown in the report". That is a gap to close with the supplier, not a clean result.

More about LightRay in Claude: [lightray.ai/claude](https://www.lightray.ai/claude?ref=gh_vendorsop)
