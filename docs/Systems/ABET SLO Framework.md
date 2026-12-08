---
project: cobot-curriculum
type: system
date: 2026-12-05
status: active
tags: [cobot-curriculum, abet, slo, system]
related:
  - "[[Industry Needs Assessment]]"
  - "[[SLO Mapping]]"
git_commit: 87d2082
---
# System: ABET SLO Framework

## Purpose
Map industry cobot skill needs and technical necessity requirements to ABET
EAC Student Learning Outcomes, and select the SLOs most appropriate for a
senior cobot elective (addresses CQ2).

## Two Pillars of Course Justification

### Pillar 1 — Industry Demand
Topics justified by job posting frequency data (CQ1 analysis, 25 postings).
Reflects what employers currently ask for in hiring.

### Pillar 2 — Technical Necessity
Topics justified by what cobot technology requires regardless of job posting
language. Force control, impedance control, coordinate frames, collaborative
workspace design, and ISO/TS 15066 are non-negotiable for anyone who will
actually deploy or work with cobots. Job postings lag behind technical reality.

## Pedagogical Structure
Lectures use a 2DOF planar two-link dynamic model to build conceptual
understanding and derive theory (dynamics, Jacobians, force/impedance control)
without 6DOF complexity. Labs apply those concepts on the UR5e (6DOF) in
real hardware tasks. This two-layer structure — 2DOF theory, 6DOF application
— appears throughout the course.

## ABET EAC Student Learning Outcomes (exact wording, 2025–26)
- **SLO 1:** Ability to identify, formulate, and solve complex engineering problems
  by applying principles of engineering, science, and mathematics
- **SLO 2:** Ability to apply engineering design to produce solutions that meet
  specified needs with consideration of public health, safety, and
  welfare, as well as global, cultural, social, environmental, and
  economic factors
- **SLO 3:** Ability to communicate effectively with a range of audiences
- **SLO 4:** Ability to recognize ethical and professional responsibilities in
  engineering situations and make informed judgments, which must consider
  the impact of engineering solutions in global, economic,
  environmental, and societal contexts
- **SLO 5:** Ability to function effectively on a team whose members together
  provide leadership, create a collaborative environment,
  establish goals, plan tasks, and meet objectives
- **SLO 6:** Ability to develop and conduct appropriate experimentation, analyze
  and interpret data, and use engineering judgment to draw conclusions
- **SLO 7:** Ability to acquire and apply new knowledge as needed, using
  appropriate learning strategies

> Source: ABET 2025-26 Criteria for Accrediting Engineering Programs.
> Cite as \cite{ABET2025} in the paper.

## SLO Mapping Table

| # | Course Topic | 2DOF Theory Component | UR5e Lab Component | Pillar | Primary SLO | Secondary SLO |
|---|---|---|---|---|---|---|
| 1 | Robot dynamics | Equations of motion, inertia, Coriolis for 2-link planar robot | Forward kinematics, joint space motion on UR5e | Technical necessity | SLO 1 | SLO 7 |
| 2 | Coordinate frames & TCP setup | Frame transformations, homogeneous matrices for 2DOF | Tool frame calibration, user frame, payload setup on UR5e | Both | SLO 1 | SLO 6 |
| 3 | Force control | Contact force modeling, stiffness, 2DOF force-position control | Force/torque sensor tasks, contact tasks on UR5e | Technical necessity | SLO 1 | SLO 2 |
| 4 | Impedance control | Impedance law derivation on 2DOF model | Human-guided motion, compliant contact on UR5e | Technical necessity | SLO 2 | SLO 4 |
| 5 | HRC safety standards | Collaborative workspace geometry, speed/force limits | Safety configuration, ISO 10218 / ISO/TS 15066 lab exercise | Both | SLO 4 | SLO 2 |
| 6 | Cobot programming paradigms | — | URScript, teach pendant, offline programming (RoboDK) | Industry demand | SLO 1 | SLO 7 |
| 7 | Payload & tool configuration | — | End-of-arm tooling selection, payload setup, TCP verification | Both | SLO 2 | SLO 6 |
| 8 | Collaborative workspace design | Reachability, singularities, workspace geometry for 2DOF | Workspace mapping, layout design for a cell on UR5e | Both | SLO 2 | SLO 5 |
| 9 | Machine vision & sensing | — | Vision-guided pick, sensor integration on UR5e | Industry demand | SLO 6 | SLO 1 |
| 10 | Industry applications & commissioning | Process methods: DOE, PFMEA, cycle time (conceptual) | Full cell commissioning exercise, acceptance testing | Industry demand | SLO 6 | SLO 2 |

## SLO Coverage Summary

| SLO | Topics that address it | Role in course |
|-----|----------------------|----------------|
| SLO 1 — Solve complex problems | 1, 2, 3, 6, 9 | Primary for theory-heavy topics |
| SLO 2 — Engineering design | 3, 4, 5, 7, 8, 10 | Primary for design/application topics |
| SLO 4 — Ethics & professional responsibility | 4, 5 | Safety standards — strong fit |
| SLO 6 — Experimentation & data | 2, 7, 9, 10 | Primary for all lab-assessed topics |
| SLO 7 — Acquire new knowledge | 1, 6 | Supported by independent programming tasks |
| SLO 5 — Teamwork | 8 | Needs team design activity to strengthen |
| SLO 3 — Communication | — | Not yet addressed — lab report or design presentation needed |

## Gaps and Notes
- SLO 3 (communication) has no dedicated activity yet. A lab report or
  design presentation deliverable would address it.
- SLO 5 (teamwork) is thin. Making the Week 8 workspace design lab a
  team project would strengthen this claim.
- PLC/industrial networks (high industry demand, 60% of postings) has no
  dedicated topic. Rationale: this is a cobot-specific elective, not an
  industrial automation course. PLC integration can be noted as a
  recommended co-requisite or companion course.
- Robot dynamics (Week 1) has low industry demand but high technical
  necessity — it is the mathematical foundation for force and impedance
  control in Weeks 3–4.

## Mapping Methodology
1. Identify industry skill needs from job posting analysis (CQ1)
2. Identify technically necessary skills from cobot application requirements
3. For each topic, write a competency statement (action-verb phrase)
4. Match competency statement to ABET SLO whose language it satisfies
5. Verify: does the course have an assessment activity that measures
   student performance on that SLO?
6. Keep only SLOs where an assessment activity exists or can be designed

## Status
Active — v1 mapping complete 2026-12-08. Pending refinement after CQ3
(existing course survey) and course design finalization.
