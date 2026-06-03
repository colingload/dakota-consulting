# Changelog

Notable changes to the Dakota Strategy Consulting plugin. Newest first.

## 0.1.0 — 2026-06-03 · Scaffold

**Goal:** Stand up the consulting plugin in its own public repo, mirroring the Dakota Search plugin,
so Cowork has a marketplace source for consulting work.

**Did:**
- Created `.claude-plugin/marketplace.json` (`dakota-consulting` → `consulting`) and
  `consulting/.claude-plugin/plugin.json` (v0.1.0).
- Added `/consulting:publish` command, empty `hooks/hooks.json`, README, and `DEVELOPING.md`
  (the self-contained-skills rule carried over from Dakota Search).
- Empty `skills/` and `agents/` dirs (`.gitkeep`) pending skill selection.

**Next:** Pick the first skill(s) — likely porting the CSO orchestrator + sub-agent prompts and
engagement templates from `dakota-strategy/platform/` and `templates/`, made self-contained.
