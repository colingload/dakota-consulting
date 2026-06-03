# Developing the Dakota Strategy Consulting plugin

How to update skills / improve the plugin. **GitHub (`colingload/dakota-consulting`) is the single
source of truth. Edit in one place, push, everything else pulls.**

## Setup (once)
- Open both repos together: open **`dakota-consulting.code-workspace`** (multi-root: this plugin repo
  + `dakota-strategy/`, which holds the consulting work + client data). You build the plugin here and
  test against real engagements next door.
- Local Claude Code, point at this repo:
  ```
  /plugin marketplace add colingload/dakota-consulting
  /plugin install consulting@dakota-consulting
  ```
  (Power option for instant local edits without pushing: launch with
  `claude --plugin-dir <path>/dakota-consulting/consulting`, then `/reload-plugins` after each edit.)

## The loop — improving one skill per session
1. **Open the workspace**, focus on the one skill: `consulting/skills/<skill-name>/`.
2. **Edit** its `SKILL.md` (the method) + bundle what it needs into its own `references/`,
   `templates/`, `scripts/`. Source material from `dakota-strategy/` (agent prompts, templates,
   strategy models) — but **copy/distill it INTO the skill** (see rule).
3. **Test** against a real engagement (run from the `dakota-strategy` side where the client folders
   live — these move to Google Drive as the platform migration lands).
4. **Ship:** `/consulting:publish` (commit + push this repo).
5. **In Cowork:** `/plugin marketplace update` to pull the new version.

## The one rule: skills must be self-contained
In **Cowork only this plugin repo exists** — the private repo's `clients/`, `templates/`, and
`platform/` are NOT there. So everything a skill needs (templates, distilled guides, scripts) must
live **inside the skill folder** and travel with the plugin. The only outside thing a skill touches
at runtime is the specific client folder it's pointed at (in the private repo today, Google Drive
after the platform migration). Never have a skill read a file that only exists in the private repo.

## Don't edit in two places
If you edit directly in Cowork, that copy can diverge from GitHub. Pick one edit surface (local is
recommended — git + the consulting work are here), push, and let the other pull. Never edit local
and Cowork in the same change without pulling first.
