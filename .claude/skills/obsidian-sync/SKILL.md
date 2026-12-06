---
name: obsidian-sync
description: Sync this repo's docs/ notes and the session log into the Obsidian vault under Engineering Education\Projects\cobot-curriculum\. Use when the user says "update vault", "sync to Obsidian", "sync notes", or "document progress".
---

# Skill: obsidian-sync

Triggers: "update vault", "sync to Obsidian", "sync notes", "document progress"

## Steps

1. Read CLAUDE.md to get the Obsidian vault path for the current machine.

2. For each file in docs/, write an identical copy to the Obsidian vault path
   under Engineering Education\Projects\cobot-curriculum\ (and subfolders).
   Mirror the full docs/ tree structure.

3. Write or update the session log at:
   - projects/cobot-curriculum/logs/YYYY-MM-DD.md
   - docs/Projects/cobot-curriculum/Session Logs/YYYY-MM-DD.md
   - <vault>/Engineering Education/Projects/cobot-curriculum/Session Logs/YYYY-MM-DD.md

   Session log format:
   ```
   ---
   project: cobot-curriculum
   type: session_log
   date: YYYY-MM-DD
   status: completed
   tags: [cobot-curriculum, session-log]
   git_commit: <8 char hash from git rev-parse --short HEAD>
   ---
   # Session Log — YYYY-MM-DD
   **Machine:** <from CLAUDE.md>
   **Git commit:** <full hash>

   ## Work completed
   ## Key findings
   ## Decisions made
   ## Failed attempts
   ## Open questions raised
   ## Next steps
   ```

4. Synthesize and update:
   - docs/Projects/cobot-curriculum/Key Results.md
   - docs/Projects/cobot-curriculum/Decisions Log.md
   - docs/Projects/cobot-curriculum/Open Questions.md

5. git add docs/ and commit: "docs: session sync YYYY-MM-DD"

6. Report: list every file written with word count.
