---
project: cobot-curriculum
type: infrastructure
date: 2026-12-05
status: active
tags: [cobot-curriculum, resumption]
git_commit: b48df24
---

# Resumption Guide — cobot-curriculum

## At the start of every CC session, read these files in order:

1. CLAUDE.md                                     (machines, constants, conventions)
2. projects/cobot-curriculum/PLAN.md             (current phase and priorities)
3. projects/cobot-curriculum/logs/<latest>.md    (what was done last session)
4. git log --oneline | head -10                  (recent commits)

## Then report:
1. Current HEAD commit hash
2. Last session date and summary
3. The single most important next step from PLAN.md
4. Any uncommitted files (git status)
5. Which machine you are on

## Do not write any files or run any commands until reporting is done.

## Key paths
- Repo root:    C:\Research_hub\cobot-curriculum\
- Obsidian:     C:\Users\mishrak\OneDrive - Western Washington University\Research\Research Notes\Obsidian vault notes\Engineering Education\
- llm-agent:    C:\Research_hub\llm-research-agent\ (branch: feature/analyzer)
- Literature:   literature/pdfs\ (gitignored)

## llm-research-agent commands
Search:  python run_research.py --task asee-search --query "collaborative robotics curriculum course"
REPL:    python run_research.py --task think --project cobot-curriculum
