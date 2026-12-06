---
name: paper-sync
description: Turn a cobot-curriculum finding into a paper note, an experiment-log entry, an optional figure placeholder, and mirrored notes in docs/ and the Obsidian vault. Use when the user says "write paper note", "update paper notes", or "document this result for the paper".
---

# Skill: paper-sync

Triggers: "write paper note", "update paper notes", "document this result for the paper"

## Steps

1. Ask: which result or finding should this note cover?

2. Create paper/notes/YYYY-MM-DD_<short-name>.md with:
   ```
   ---
   project: cobot-curriculum
   type: paper_note
   date: YYYY-MM-DD
   finding: <name>
   section: <which paper section this feeds>
   tags: [cobot-curriculum, paper, result]
   ---
   # Paper Note — <Finding Name>

   ## Result in one sentence
   ## Why this matters for the paper argument
   ## Suggested figure or table
   ## Draft text (1-3 sentences for the paper)
   ## What still needs to be shown
   ## Which section: (introduction / background / industry-needs / slo-mapping / course-design / results / conclusion)
   ```

3. Append a summary entry to paper/notes/experiment_log.md.

4. If a figure is suggested, add a placeholder entry to paper/sections/results.tex.

5. Create a mirror note at:
   - docs/Projects/cobot-curriculum/Paper Notes/YYYY-MM-DD_<short-name>.md
   - <vault>/Engineering Education/Projects/cobot-curriculum/Paper Notes/YYYY-MM-DD_<short-name>.md

6. Report: files written, which paper section this feeds.
