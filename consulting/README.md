# Dakota Strategy Consulting — Claude Code Plugin

One plugin for the Dakota Strategy **consulting** workflow: run engagements across the strategy
cascade (corporate → business → functional), onboard clients, and generate deliverables — from the
terminal **or** Claude Cowork.

> **Status: scaffold (v0.1.0).** Structure and dev workflow are in place; the skills, agents, and
> commands are intentionally empty pending skill selection. See [`DEVELOPING.md`](../DEVELOPING.md).

## Where it sits (code vs. data)

```
Consulting/
├── dakota-consulting/   THIS PLUGIN — skills, commands, agents, hooks            ← code (public)
├── Website/             marketing site (separate public repo)
└── dakota-strategy/     consulting work + client data (private; → Google Drive)  ← data
```

**Code vs. data:** the plugin never stores client data. At runtime it reads/writes the client
folder it's pointed at — which lives in the private `dakota-strategy/` repo today and moves to
Google Drive (one duplicated folder per client). Only the plugin code lives in this public repo.

## Install / activate

This plugin lives in its **own public repo** (`colingload/dakota-consulting`), separate from the
private `Dakota-Strategy` repo (which holds the consulting work + confidential client data).

**In Cowork:** Create plugin → Add marketplace → `colingload/dakota-consulting` → install **consulting**.

**In Claude Code (local):**
```
/plugin marketplace add colingload/dakota-consulting
/plugin install consulting@dakota-consulting
```
(or point `--plugin-dir` at a local clone of this repo for live editing).

After pushing changes, pull them with **`/plugin marketplace update`** in Cowork (or `/consulting:publish`
from a local clone to ship).

## Commands

| Command | What it does |
|---|---|
| `/consulting:publish` | Commit + push this plugin repo so Cowork can `/plugin marketplace update` |

_(More commands land as skills are added.)_

## Skills

_None yet._ Candidates to port from `dakota-strategy/platform/agents/` (CSO orchestrator +
CFO / CRO / COO / HR / Legal / CEPA sub-agents) and `templates/` — each made **self-contained**
(see `DEVELOPING.md`).

## Agents

_None yet._

## Build status (v0.1.0)

Scaffold only — `.claude-plugin` manifests, the publish command, hooks, and this README are in
place. Next: pick the first skill(s) and port them self-contained.
