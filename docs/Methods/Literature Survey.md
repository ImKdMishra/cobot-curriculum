---
project: cobot-curriculum
type: method
date: 2026-12-05
status: planned
tags: [cobot-curriculum, literature-survey, method]
git_commit: b48df24
---
# Method: Literature Survey

## Tool
llm-research-agent (repo: ImKdMishra/llm-research-agent, branch: feature/analyzer)

## Search Targets
- ASEE PEER: cobot courses, curriculum development, SLO design, industrial robotics education
- IEEE Xplore: collaborative robotics, human-robot interaction education
- Google Scholar: cobot university courses, robotics curriculum ABET

## Key Commands
Search: python run_research.py --task asee-search --query "collaborative robotics curriculum course"
REPL:   python run_research.py --task think --project cobot-curriculum

## Output
Reading notes in literature/notes/<AuthorYYYY>.md
Annotated bibliography in literature/bibliography.md
