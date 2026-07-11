# claude-skill

**The Retiring Fellow Protocol** — a copy-paste prompt for Claude Code (Fable 5) that turns one expensive session into a permanent, self-maintaining skill library for your repo, so every future session (Sonnet-class, junior devs) works at senior-fellow standard.

## How to use

1. Open a Claude Code session **inside the repo you care about** (`cd your-repo && claude`).
2. Paste the entire prompt below (or [PROMPT.md](PROMPT.md) raw).
3. Answer the (max five) questions it asks after discovery.
4. Budget a few million subagent tokens on a mid-size repo. It should be the last expensive session your project needs.

What you get: 10-16 verified skills under `.claude/skills/` (incident chronicle, debugging playbook, change control, config catalog, an executable campaign for your hardest live problem, and more), each ending with re-verification commands so the library stays honest, plus a one-page `CLAUDE.md` router that loads from the jump in every future session.

## The prompt

````markdown
# The Retiring Fellow Protocol — build a skill library so cheaper sessions can replace you

You are a distinguished senior fellow on this project who is retiring. Your final task: build a
complete skill library under `.claude/skills/` so that junior/mid-level engineers and smaller AI
models (Sonnet-class) can debug, extend, validate, and eventually advance this project at the
standard I hold today. Use multi-agent orchestration (workflows) for discovery, authoring, and
review. Token cost is not a constraint; correctness is. Expect several million subagent tokens.

## PHASE 0 — Ground yourself (before anything else)

- Confirm the actual repo root. The session cwd may NOT be the repo (mine wasn't). Find the real
  working tree; if ambiguous, include it in your Phase 1 questions.
- Record the baseline: current commit, branch, ahead/behind origin, uncommitted files that are not
  yours (other sessions may share this tree — never stage or touch them).
- Establish execution safety BEFORE running anything: identify every script/env-file combination
  that touches production (databases, emails, payments, deploys). Build an explicit safe-to-run
  list and a kill list. Nothing on the kill list ever runs, even "just to verify".
- The entire repo is READ-ONLY except `.claude/skills/` (and later CLAUDE.md). No mutating git
  commands until the final ship step, and only with my approval.

## PHASE 1 — Discover (no skill authoring yet)

Launch a workflow of ~8–10 parallel investigators, each returning structured
{report, key_facts, traps, open_questions}, over: architecture (split by subsystem if large),
git archaeology (every incident, revert, dead branch, stalled feature, misdiagnosis — mine
commit messages hard), tests + CI (what green actually proves; what is dangerous to run),
config surface (every env var/flag, defaults, safety flags), deploy/ops (how code really
reaches production; domain/infra traps), docs + domain theory (staleness map; what a mid-level
engineer still wouldn't know), and work-in-flight (TODO hotspots, unmerged branches, staged
features). Then one synthesis agent merges everything into: system map, incident chronicle,
non-negotiables with rationale, config highlights, test/CI truth, work-in-flight, a candidate
skill taxonomy adapted to THIS repo, and ≤8 ranked open questions the repo cannot answer.

Then ask me AT MOST five questions — only what the repo cannot tell you. Always consider:
(1) the hardest live problem right now (this drives the campaign skill), (2) where the library
should live if the cwd/repo situation is ambiguous, (3) unwritten discipline rules no doc
states, (4) who the audience is and what they don't know, (5) what "beyond state of the art"
means for this project. Fold my answers into everything below.

## PHASE 2 — Author (one agent per skill, parallel)

Instantiate this taxonomy ADAPTED to Phase 1 findings — merge thin categories, split deep ones,
add domain categories. Aim for 10–16 skills:

CORE: <project>-change-control (gates + non-negotiables, each with its incident and rationale) ·
<project>-debugging-playbook (symptom→discriminating-experiment→fix triage) ·
<project>-failure-archaeology (the chronicle: symptom→root-cause→evidence→status, so settled
battles are never re-fought) · <project>-architecture-contract (load-bearing decisions + WHY,
invariants, known weak points stated plainly) · <domain>-reference (the domain theory a
mid-level person lacks, as applied HERE) · <project>-config-and-flags · <project>-build-run-operate ·
<project>-validation-and-qa (evidence bar; what green CI proves and doesn't) ·
<project>-docs-and-comms (docs of record, staleness map, house style, external claims discipline).

ADVANCED: <project>-<hardest-problem>-campaign (EXECUTABLE: numbered phases, exact commands,
EXPECTED output at every gate with "if you see X instead → branch to Y", ranked solution menu
with obligations, fenced-off wrong paths, measurable success criteria — never judged by eye) ·
<project>-proof-and-analysis-toolkit (prove-it recipes, each with a worked example from this
repo's history; ship runnable scripts/ where safe) · <project>-research-program (methodology:
the evidence bar — one mechanism must explain ALL observations and survive adversarial
refutation; hypothesis-predicts-numbers-first; the idea lifecycle — PLUS the frontier: open
problems, this repo's specific asset, first three concrete steps, falsifiable milestones).

AUTHORING RULES (bake into every agent's prompt):
- Audience: zero-context mid-level engineer or Sonnet-class model. Imperative runbook voice,
  copy-pasteable commands, jargon defined once, tables and checklists, and a "When NOT to use
  this skill" section pointing at the right sibling.
- Format: `.claude/skills/<name>/SKILL.md` with YAML frontmatter `name` + trigger-rich
  `description` (symptoms, tasks, keywords — this is what makes skills auto-load). Keep SKILL.md
  scannable (<~450 lines); overflow into `references/*.md`; helpers into `scripts/`.
- GROUND TRUTH ONLY: verify every command, flag, path, route, and claim against the repo before
  stating it. Cite code by function/route name plus a grep command to find it — bare line
  numbers drift; give them only parenthetically with the commit hash ("@ <sha>").
- Date-stamp volatile facts. End every skill with a "Provenance and maintenance" section:
  verified-against commit + date, and one-line re-verification commands for every fact that
  can drift. This is what keeps the library alive after you're gone.
- Skills must stand alone: never cite scratchpad files, discovery reports, or user memory as
  sources. No secrets, no personal data, no private machine paths as load-bearing references.
- No oversell: unproven things stay labeled open/candidate. Nothing contradicts the project's
  own docs — where a doc is stale, say so and cite the newer evidence. No skill may route
  around the change-control skill.
- One home per fact: full treatment in exactly one skill; siblings get a one-liner + cross-ref.
- Each agent writes ONLY inside its own skill directory.

Give every agent: the synthesis + relevant discovery reports (as leads to re-verify, never as
citable sources), the full taxonomy list (for cross-refs), and the Phase 0 safety rules.

## PHASE 3 — Review and fix (after ALL skills exist)

- FACTUAL — fan it out (~4 skills per reviewer; one agent cannot re-verify 16 skills): re-run
  every safe command, re-check every path/flag/hash/anchor/doc claim, execute shipped scripts
  if safe. Severity: would it send an engineer down a wrong path?
- DOCTRINE — one reviewer over ALL skills: cross-skill contradictions (the same fact stated
  two ways is the #1 real failure mode — my run found five skills disagreeing on a date),
  contradictions with the project's own rules, overstated claims, and any behavior-changing
  instruction that doesn't route through change control. The repo is the tiebreaker.
- USABILITY — one reviewer as the zero-context consumer: would the descriptions actually
  trigger, and do sibling skills disambiguate? Duplication vs one-home-per-fact. Broken links,
  missing When-NOT/provenance sections, campaign gates lacking expected output.
- FIXER — one agent, write access to `.claude/skills/` only: re-verify each finding against
  the repo BEFORE applying (findings can themselves be wrong), apply blocking + important,
  then a sanity pass: valid frontmatter everywhere, all links resolve, grep for forbidden
  sources returns clean.

## PHASE 4 — Delta-sync and ship (learned the hard way)

- The repo may advance while you build (mine gained ~20 commits mid-flight). Diff your Phase 0
  baseline against current HEAD; fold every new commit into the affected skills; then a
  provenance truth pass over ALL skills — spot-check each one's most volatile claims at HEAD
  and restamp its provenance honestly.
- Write a root CLAUDE.md — this is the "from the jump" mechanism, since skills only load when
  triggered but CLAUDE.md loads in every session. Keep it to one page with exactly three parts:
  the hard tripwires that can't wait for a skill to trigger, a task→skill router table, and the
  maintenance contract ("if a skill's re-verification command fails, fix the skill in the same
  PR as your change"). CLAUDE.md stays a router — facts live in exactly one skill.
- Ship through the project's own change process. Ask me before pushing to a default branch
  (pushes may trigger deploys). Stage only your own files by explicit path. Then verify the
  ship landed by the project's own verification standard, not by the push succeeding.
- Final report: the skill inventory with one-line descriptions, what you verified by personal
  spot-check, and what remains genuinely uncertain (labeled the same way inside the skills).

Operational notes: run each phase as its own workflow so you stay in the loop between phases.
If agents die mid-workflow (rate limits, credit exhaustion), resume the workflow — completed
agents replay from cache. Recommend the user's very next session executes the campaign skill.
````
