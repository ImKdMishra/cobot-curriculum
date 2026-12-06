# Project: Collaborative Robotics — A Technical Elective Course for Engineering Students

## Machines

### Alienware Desktop Workstation (PRIMARY)
Host: ENGD-E-H92ZLC4
OS: Windows 11 Enterprise 10.0.26200
CPU: Intel Core Ultra 9 285K, 24 cores
GPU: RTX 5090, 32 GB VRAM, CUDA 13.3
RAM: 64 GB
Repo: C:\Research_hub\cobot-curriculum
Obsidian: C:\Users\mishrak\OneDrive - Western Washington University\Research\Research Notes\Obsidian vault notes\Engineering Education\
Venv: N/A — curriculum research project, no simulation code
Max Ollama: 70B (partial offload)
Role: Primary — all writing, literature analysis, curriculum development

### VR Room Workstation Alpha
Host: Dell Precision 3680
GPU: RTX 4090, 24 GB VRAM
Repo: (clone when needed)
Obsidian: C:\Users\mishrak\OneDrive - Western Washington University\Research\Research Notes\Obsidian vault notes\Engineering Education\
Role: Secondary — heavy LLM analysis runs if needed

### Office Workstation
Host: Intel i7-14700K build
GPU: RTX 2000 Ada, 16 GB VRAM
Repo: (clone when needed)
Obsidian: C:\Users\kirti\OneDrive - Western Washington University\Research\Research Notes\Obsidian vault notes\Engineering Education\
Role: Tertiary — lighter analysis, writing sessions

## Commit Conventions
feat:     new course content, new framework element
exp:      literature search run + findings
result:   confirmed publishable finding
fix:      correction to content or structure
paper:    paper writing progress
docs:     documentation / vault sync
chore:    maintenance, restructuring
lit:      literature notes added

## Post-Session Steps
1. git commit with "chore:" prefix
2. Update session log: "write session log"
3. Sync to Obsidian: "update vault"
4. Push: git push origin main

## Post-Result Steps
1. git commit with "result:" prefix
2. Write paper note: "write paper note"
3. Update docs/Projects/cobot-curriculum/Key Results.md
4. Update PLAN.md if this changes next priority

## No Co-Author Commits
Never add Co-Authored-By trailers.

## Obsidian Sync
Say "update vault" or "sync notes" to trigger obsidian-sync skill.
Say "write paper note" to trigger paper-sync skill.

## Key Constants
PROJECT_NAME: cobot-curriculum
PROGRAM: Engineering Education Research
RESEARCHER: Kirti D. Mishra (mishrak@wwu.edu)
INSTITUTION: Western Washington University
GITHUB: https://github.com/ImKdMishra/cobot-curriculum
LAB_HARDWARE: UR5e collaborative robots
TARGET_VENUE: ASEE Annual Conference (primary); IEEE Transactions on Education (secondary)
COURSE_STRUCTURE: 10 lectures + 10 labs, senior elective
PREREQ_COURSE: Industrial Robotics (WWU)
LLM_RESEARCH_AGENT: https://github.com/ImKdMishra/llm-research-agent (branch: feature/analyzer)

## Central Research Questions
CQ1: What industry skills gaps exist for cobots in Washington state and nationally?
CQ2: Which ABET SLOs best capture cobot competencies for a senior elective?
CQ3: How have other institutions structured cobot/HRI courses and what can we learn?
CQ4: What is the optimal lecture-lab sequence for 10 weeks on a UR5e platform?
CQ5: What generalizable framework emerges from this design process for industry-driven curriculum development?
