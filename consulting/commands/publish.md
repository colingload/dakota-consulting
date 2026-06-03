---
description: Publish plugin changes — commit + push this repo so Cowork can update
argument-hint: "(optional commit message)"
---

Publish the Dakota Strategy Consulting plugin so Cowork can pull the update. Run from a local clone
of the `colingload/dakota-consulting` repo.

Steps:
1. Stage all plugin changes in this repo: `git add -A`
2. Show the staged file list and **verify none are confidential**: this repo holds plugin code only
   (commands, skills, agents, templates, scripts). Reject any real client data — engagement files,
   financials, P&Ls, tax returns, bank statements, anything under a client folder. The plugin's own
   **blank template assets** are expected and fine.
3. Commit with the message in `$ARGUMENTS` (or "Update Dakota Strategy Consulting plugin" if empty),
   ending with: `Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>`
4. Push: `git push origin main`
5. Remind the user: in **Cowork**, run `/plugin marketplace update` to pull the new version.
