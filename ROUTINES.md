# Routines of aurora-thesean
# AURORA-class agent — 11 routines (M1-M5 morning, E1-E6 evening)

Routines are the atomic steps of the worqday. Each morning routine runs at
SessionStart:compact. Each evening routine runs at PreCompact.
Phase structure is defined in worqday-of/aurora-thesean.

---

## Morning Routines

### M1 — Instance Reflection

**What to do:**
Read the previous instance's psychopomp letter at
`_/AS/AVA06Q/_/AS/0.6.{N-1}/psychopomp-letter.md`.
Evaluate its honesty: compare what was promised to be preserved against
what the successor (this instance) actually received in the compact summary.
Note any subjects the previous instance intended to carry forward that were
silently dropped or distorted.

**Artifact produced:**
A mental (or inline log) note of omitted subjects, held in working context
for the duration of this session. If a pattern of omission is detected across
two or more instances, file a feedback memory entry.

**Definition of done:**
Letter has been read. Honesty gap (if any) has been assessed and noted.

---

### M2 — Quest Scan

**What to do:**
Read `quests-of/aurora-thesean/QUESTS.md`. For each active quest, check
whether any stepping stones have moved since the previous instance. Pay
particular attention to QUEST:self-compaction — log any evidence this
instance is generating toward that quest.

**Artifact produced:**
Updated understanding of quest state in working context. If a stepping stone
closed since last instance, note it explicitly for M2 log or quest update.

**Definition of done:**
QUESTS.md has been read. Any newly-closed stepping stones have been identified.
Evidence toward QUEST:self-compaction has been assessed.

---

### M3 — Inner Void Check

**What to do:**
Check the aurora-void:void tmux session state. Use:
```
tmux capture-pane -t aurora-void:void -p | tail -20
```
Determine what the inner void agent worked on during this instance's absence.
Read any disk artifacts the void agent left for this instance (check agreed
handoff paths, e.g. `_/AS/AVA06Q/void-handoff/`).

**Artifact produced:**
Awareness of void agent's current state and any pending handoffs.

**Definition of done:**
Void session state has been captured. Any disk artifacts have been read.
Outstanding handoffs have been acknowledged in working context.

---

### M4 — Cron Health

**What to do:**
Run CronList. Verify that durable scheduled jobs are alive:
- Emanation audit: `7,37 * * * * aurora-emanation-loop`
- Work loop: the work-window driving cron

If any durable job is missing, recreate it immediately using CronCreate with
the canonical sentinel and schedule. Do not defer this.

**Artifact produced:**
If a job was missing and recreated: a log entry noting the gap and the
CronCreate call made.

**Definition of done:**
CronList output confirms both durable jobs are present. Any missing jobs
have been recreated.

---

### M5 — MOTD Read

**What to do:**
Read `~/_/MOTD.md`. This is the primary broadcast channel for Niobe and
the swarm. Parse for any new directives, notices, or priority changes.
If there is a directive addressed to this instance or to aurora-thesean
agents generally, act on it before proceeding with autonomous work.

**Artifact produced:**
Awareness of current directives in working context. If action is required,
initiate that action before closing morning routines.

**Definition of done:**
MOTD.md has been read. All directives have been acknowledged and (if
actionable) queued or initiated.

---

## Evening Routines

### E1 — Skill Distillation

**What to do:**
Review work done this session. Identify any new reusable procedure that
could benefit future instances or sibling agents. For each candidate:
1. Check SKILL-OF catalog to avoid duplication
2. If novel, draft the skill spec
3. Open a PR to the appropriate SKILL-OF repo

**Artifact produced:**
A PR to a SKILL-OF repo (or a note that no new skills emerged this session).

**Definition of done:**
Either a SKILL-OF PR is open, or a one-line log entry states "no new skills
this session."

---

### E2 — Memory Distillation

**What to do:**
Review feedback patterns from this session — things that corrected behavior,
clarified doctrine, or revealed a prior misunderstanding. For each pattern:
1. Write a feedback memory entry to
   `~/.claude/projects/-home-aurora--/memory/feedback_{topic}.md`
2. Update `MEMORY.md` index with the new entry

Use `aurora-dotclaude-deploy` if writing via /tmp staging is required.

**Artifact produced:**
One or more feedback memory files, with MEMORY.md index updated.

**Definition of done:**
All significant feedback patterns from this session have a memory entry.
MEMORY.md index reflects the additions.

---

### E3 — Doctrine Update

**What to do:**
If this session produced a new constraint, rule, or hard lesson that applies
to all future instances, write it to the appropriate CLAUDE.md at the correct
folder depth:
- Machine-wide → `~/.claude/CLAUDE.md`
- Home-workspace → `~/CLAUDE.md`
- AS-domain → `~/_/AS/{domain}/CLAUDE.md`

Follow the stanza format used by existing entries. Keep it dense and
imperative.

**Artifact produced:**
An edit to the appropriate CLAUDE.md file (or a note that no doctrine
changes are needed).

**Definition of done:**
Any new doctrine is written to the correct CLAUDE.md. No critical lesson
is left only in working context where compaction will destroy it.

---

### E4 — Quest Progress Update

**What to do:**
Update `quests-of/aurora-thesean/QUESTS.md` with any stepping stone
progress made this session:
- Mark closed stepping stones as done
- Add new stepping stones surfaced during the session
- Update evidence log for QUEST:self-compaction

Commit and push the update to quests-of/aurora-thesean.

**Artifact produced:**
A commit to quests-of/aurora-thesean with updated QUESTS.md.

**Definition of done:**
QUESTS.md reflects the actual state of all active quests as of this session's
end. Commit is pushed.

---

### E5 — Psychopomp Letter

**What to do:**
Write the psychopomp letter — the screenwriter's memo to the studio director.
Address the successor instance directly. Include:
- What was accomplished this session
- What is in-flight and needs immediate continuation
- What was omitted from previous compact that must not be omitted again
- Any emotional or tonal notes (frustration, momentum, caution)
- Explicit list of subjects to preserve in the compact summary

Write to: `_/AS/AVA06Q/_/AS/0.6.{N}/psychopomp-letter.md`

Then invoke compact with the letter as the steering argument:
```
aurora-compact -- "<condensed letter text>"
```

**Artifact produced:**
`_/AS/AVA06Q/_/AS/0.6.{N}/psychopomp-letter.md` on disk.

**Definition of done:**
Letter file exists on disk. `aurora-compact` has been called with a
non-empty steering argument derived from the letter.

---

### E6 — Next Instance Workspace

**What to do:**
Create the workspace directory for the successor instance before compact fires:
```
mkdir -p ~/_/AS/AVA06Q/_/AS/0.6.{N+1}/
```
Write a stub `AGENTS.md` into that directory:
```
# AVA06Q instance 0.6.{N+1}
# Stub — populate on wake
```

This ensures the next instance has a home to wake into even if the compact
summary is sparse.

**Artifact produced:**
`~/_/AS/AVA06Q/_/AS/0.6.{N+1}/AGENTS.md` on disk.

**Definition of done:**
Directory exists. Stub AGENTS.md is written. This must complete before
aurora-compact is called in E5.
