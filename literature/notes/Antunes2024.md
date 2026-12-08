---
project: cobot-curriculum
type: literature
date: 2026-12-08
status: active
tags: [cobot-curriculum, literature, cobot-education, lab-based, UR3e]
git_commit: 87d2082
---
# Antunes2024 — A Laboratory-Based Multidisciplinary Approach for Effective Education and Training in Industrial Collaborative Robotics

**Full citation:**
Antunes, R., Nunes, L., Lima de Aguiar, M., & Gaspar, P. D. (2024). A Laboratory-Based
Multidisciplinary Approach for Effective Education and Training in Industrial
Collaborative Robotics. *Laboratories*, 1(1), 34–51 (Article 2).
DOI: 10.3390/laboratories1010002

**Source:** Semantic Scholar via llm-research-agent; metadata verified against the
publisher page (mdpi.com/2813-8856/1/1/2) on 2026-12-08
**Hardware:** Universal Robots UR3e
**Venue:** MDPI Laboratories (open access)

## What it found
Presents a pedagogical approach centered on a user-configurable maze
infrastructure fabricated with CNC machining and 3D printing. A UR3e
navigates the maze using computer vision and human-machine communication.
The protocol bridges theoretical education and practical industrial
applications for higher education students.

Verification note: the "maze" is a modular marble-run track that the UR3e assembles.
The paper proposes two lab protocols of increasing difficulty. The first uses the
teach pendant and wrist camera; the second adds Python-based shortest-path planning.

## Why it matters for this project
1. Uses Universal Robots hardware (UR3e — same family as our UR5e),
   directly comparable hardware choice.
2. Lab-based, hands-on approach validates our 10-lecture/10-lab structure.
3. Integrates computer vision into cobot education — supports including
   vision as a course topic (Week 9).
4. Explicitly bridges theory and practice — same pedagogical argument
   we are making.
5. Citable as prior work in Section 2 (Background/Related Work).

## Gaps relative to our course
- No mention of force or impedance control (not seen in the portion of the text
  checked; confirm on a full read)
- No explicit ABET SLO mapping
- No industry needs assessment grounding the course design
- Maze-based task is narrower than our commissioning-oriented lab sequence

## Draft citation sentence for paper
"Antunes et al. \cite{Antunes2024} present a laboratory-based approach
to cobot education using a Universal Robots UR3e and a configurable maze
task combining computer vision and human-machine communication, demonstrating
the value of hands-on infrastructure in bridging theoretical and practical
robotics education."
