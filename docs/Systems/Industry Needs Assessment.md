---
project: cobot-curriculum
type: system
date: 2026-12-05
status: active
tags: [cobot-curriculum, industry-needs, system]
related:
  - "[[ABET SLO Framework]]"
  - "[[Existing Course Survey]]"
git_commit: 675d314
---
# System: Industry Needs Assessment

## Purpose
Document cobot skill gaps in Washington state and nationally to ground the course
design in real workforce needs (addresses CQ1).

## Data Collection
- 25 job postings collected 2026-12-08
- 14 Washington state, 11 national
- Sources: Indeed (search results panel), LinkedIn (without login)
- Role types: manufacturing, automation, robotics, controls, process engineer
- Known limitations: Indeed blocked after ~25 loads; LinkedIn limited to
  3 views per session without login; WA sample biased toward aerospace
  (Blue Origin x3, Janicki x2, AWS x2); UR5/UR10 search terms returned
  zero WA results — employers name brand not model
- Raw data: `projects/cobot-curriculum/data/job-postings-raw.md`
- Coded data (11 skill categories, tier, WA flag, coding rules):
  `projects/cobot-curriculum/data/job-postings-coded.md`
- Tier split: 17 engineer (E), 5 technician (T), 3 unknown/programmer (U)

## Skill Frequency Results

| Skill | Category | WA | National | Total | % all | % engineer | Tier focus |
|-------|----------|----|----------|-------|-------|------------|------------|
| A | Robot programming | 5 | 10 | 15 | 60% | 65% (11/17) | Both |
| D | PLC / HMI / industrial networks | 7 | 8 | 15 | 60% | 59% (10/17) | Both |
| G | Commissioning / acceptance testing | 8 | 7 | 15 | 60% | 53% (9/17) | Both (technician-leaning) |
| C | Safety and standards | 6 | 6 | 12 | 48% | 59% (10/17) | Engineer |
| H | Machine vision / sensing | 7 | 5 | 12 | 48% | 65% (11/17) | Engineer |
| F | Simulation / offline programming | 5 | 5 | 10 | 40% | 41% (7/17) | Both |
| E | End-of-arm tooling | 5 | 3 | 8 | 32% | 35% (6/17) | Both |
| I | Process methods (DOE, PFMEA, Cp/Cpk, cycle time) | 6 | 2 | 8 | 32% | 47% (8/17) | Engineer |
| J | HRC principles (force/impedance, workspace) | 3 | 2 | 5 | 20% | 24% (4/17) | Engineer (low overall) |
| K | AI / robot learning | 4 | 1 | 5 | 20% | 24% (4/17) | Engineer (low overall) |
| B | Coordinate frames / TCP / payload | 1 | 3 | 4 | 16% | 18% (3/17) | Both (low overall) |

Tier focus: *Engineer* = engineer % is at least 2× the technician+unknown %;
*Both* = within a factor of 2. Full breakdown (WA vs national %, technician-only counts) is in
`projects/cobot-curriculum/data/skill-frequency-table.md`.

Key findings from the table:
- Integration skills (programming, PLC/networks, commissioning) each appear in 60% of postings.
- HRC-specific content appears in 20% of postings; ISO/TS 15066 is named once.
- Process methods appear in 47% of engineer postings and 0% of technician/unknown postings.
- National postings are programming-heavy (91% vs 36% WA); WA leans toward process methods and AI.
- Universal Robots is named in 10/25 postings, and 9 of those 10 also name other OEMs.

## Course Topic Recommendations

Classified by % of engineer-tier postings (n = 17): **CORE** >50% (≥9 postings),
**SUPPORTING** 25–50% (5–8), **OPTIONAL** <25% (≤4).

| Skill | % eng | Class | Preliminary topic (PLAN.md) | Suggested week* |
|-------|-------|-------|-----------------------------|-----------------|
| A Robot programming | 65% | **CORE** | Cobot programming paradigms | Wk 2–3 (pendant, waypoints, URScript), Wk 4 (I/O, scripting) |
| H Machine vision / sensing | 65% | **CORE** | Collaborative workspace design (no direct topic) | Wk 8 |
| C Safety and standards | 59% | **CORE** | Human-robot collaboration and safety standards | Wk 1 (lab safety, risk-assessment primer), Wk 7 (ISO 10218, ISO/TS 15066, ISO 13849) |
| D PLC / HMI / industrial networks | 59% | **CORE** | Cobot programming paradigms (no direct topic) | Wk 4 (UR ↔ PLC over EtherNet/IP or PROFINET, digital I/O handshakes) |
| G Commissioning / acceptance testing | 53% | **CORE** | Industry applications and case studies (no direct topic) | Wk 9 (FAT/SAT-style acceptance test of student cells) |
| I Process methods | 47% | SUPPORTING | Collaborative workspace design | Wk 8 (cycle time, takt, layout); DOE in lab reports throughout |
| F Simulation / OLP | 41% | SUPPORTING | Cobot programming paradigms | Wk 3 (URSim / RoboDK offline programming), reused Wk 9 |
| E End-of-arm tooling | 35% | SUPPORTING | Payload and tool configuration | Wk 5 |
| J HRC principles | 24% | OPTIONAL† | Force control and impedance control; Collaborative workspace design | Wk 6 |
| B Frames / TCP / payload | 18% | OPTIONAL† | Payload and tool configuration | Wk 5 |
| K AI / robot learning | 24% | **OUT OF SCOPE** | Industry applications and case studies | Wk 10 (one case-study lecture only) |

\*Provisional 10-week sequence for discussion. CQ4 will set the final sequence:
1 Intro, industry applications, lab safety · 2 Programming paradigms I ·
3 Programming II + offline programming · 4 I/O and PLC integration ·
5 Payload, TCP, and tooling · 6 Robot dynamics, force and impedance control ·
7 HRC and safety standards · 8 Collaborative workspace design, vision, cycle time ·
9 Integration and commissioning · 10 Industry case studies and capstone demo.

**†Retain B and J despite OPTIONAL frequency.** Both fall below the 25% threshold, but
neither is optional in practice on a UR5e.
- TCP and payload setup (B) must be configured correctly before any cobot runs safely.
  Postings probably omit it because employers assume it as basic knowledge, not because
  they don't need it.
- Force and impedance control (J) is the technical feature that defines a cobot. Without
  it the course becomes generic industrial robotics, which the prerequisite already covers.

Recommendation: teach B and J as enabling content inside CORE labs, not as standalone
lecture weeks.

**OUT OF SCOPE rationale.**
- K (VLA, imitation and reinforcement learning, Isaac Lab training) is concentrated in
  WA aerospace and startup R&D roles. It needs GPU and ML prerequisites beyond a senior
  mechanical/manufacturing elective, and it would crowd out CORE content.
- Present in the data but not coded, and also out of scope: AMR/AGV fleet orchestration
  (P9, P12); distributed-systems software (P9); lab-automation scheduling software (P25);
  servo-loop tuning and firmware (P21); weld/NDT process qualification (P11, P13).

**Gaps in the PLAN.md topic list.**
- Three CORE skills (H vision, D PLC/networks, G commissioning) have no dedicated
  preliminary topic. Consider adding "Cell integration and commissioning" and
  "Perception for cobots" as named topics.
- "Robot dynamics" has weak direct industry signal: kinematics and dynamics are named in
  only P3, P20, and P22. Recommend folding dynamics into the force/impedance control week
  (Wk 6) rather than giving it a full week.

## Preliminary ABET SLO Connections

CORE skills only. Strength: ●●● strong · ●● moderate · ● weak/forced (flagged).

**A — Robot programming**
- SLO 7, *acquire and apply new knowledge using appropriate learning strategies* (●●●):
  9 of 10 UR-naming postings expect fluency across multiple OEM languages, so the durable
  outcome is learning a new robot environment independently, not URScript itself.
- SLO 1, *identify, formulate, and solve complex engineering problems* (●●): programming
  becomes problem formulation only when labs are open-ended (e.g., decomposing a
  pick-and-place task under reach and cycle-time constraints). ⚠ Weak if labs are
  scripted step-by-step.

**H — Machine vision / sensing**
- SLO 6, *develop and conduct appropriate experimentation, analyze and interpret data,
  use engineering judgment to draw conclusions* (●●●): vision and F/T integration require
  calibration experiments, measurement-error analysis, and threshold-setting judgment.
- SLO 2, *apply engineering design to produce solutions meeting specified needs* (●●):
  choosing a sensing modality for a cell requirement (part presence, pose, contact force)
  is a design decision.

**C — Safety and standards**
- SLO 2, *…with consideration of public health, safety, and welfare* (●●●): the SLO wording
  names safety directly. Risk assessment and safeguarding design per ISO 10218 and
  ISO/TS 15066 is the clearest case of safety-constrained design in the course.
- SLO 4, *recognize ethical and professional responsibilities* (●●●): standards compliance
  and pre-run safety-function verification (P13) are professional responsibilities that
  carry liability for injury to co-workers.

**D — PLC / HMI / industrial networks**
- SLO 2, *apply engineering design to produce solutions meeting specified needs* (●●):
  integrating the cobot with a PLC to meet a cell sequence specification is system-level
  design.
- SLO 7, *acquire and apply new knowledge* (●●): protocols (EtherNet/IP, PROFINET, Modbus)
  vary by site and are typically learned on the job from vendor documentation.
- ⚠ **Flag:** PLC integration is mainly a technical/tool skill. No SLO captures it
  directly, and both mappings depend on how the lab is framed.

**G — Commissioning / acceptance testing**
- SLO 6, *develop and conduct appropriate experimentation…* (●●●): writing and running an
  acceptance-test protocol (FAT/SAT) and judging pass/fail against a specification is
  experimentation plus engineering judgment.
- SLO 3, *communicate effectively with a range of audiences* (●●●): postings pair
  commissioning with test reports, SOPs, runbooks, and operator training (P2, P12, P16, P17),
  which means writing for engineers, operators, and customers.
- SLO 5, *function effectively on a team* (●●): commissioning is cross-functional (P13 lists
  EHS, Quality, robot OEMs, and integrators), which suits team-based capstone cells.

**SLOs implicated by CORE skills:** strong: SLO 2, 3, 4, 6, 7; moderate: SLO 1, 5.
SLO 2 and SLO 6 each have two CORE skills behind them and are the best candidates for
the course's primary assessed outcomes (carry forward to Phase 3, CQ2).

## Key Findings for Paper
1. **Cobot demand is integration demand.** In 25 recent job postings (14 WA, 11
   national), the most frequent skills were robot programming, PLC/industrial-network
   integration, and commissioning (60% each). Engineer-tier postings added machine
   vision (65%) and safety-system design (59%). Industry wants engineers who can bring a
   cobot into a working, safeguarded cell, not only program an arm.
2. **Collaboration-specific competencies are under-specified by employers.** Only 20% of
   postings mentioned force/impedance control or collaborative workspace limits, and
   only one named ISO/TS 15066. Safety demand (48%) is framed as general machine safety.
   This gap between what makes cobots distinctive and what postings ask for motivates a
   course that teaches HRC principles explicitly as the foundation for safe deployment.
3. **Process engineering separates the engineer tier, and demand is vendor-agnostic.**
   DOE, PFMEA, capability, and cycle-time methods appeared in 47% of engineer postings
   and in none of the technician-level postings. Universal Robots was named in 40% of
   postings, but 9 of those 10 also listed FANUC, ABB, or KUKA. A senior elective should
   therefore build transferable, analysis-driven skills rather than single-vendor
   operation.

## Data Limitations
- 25 postings is a small sample
- WA sample leans aerospace — may not represent manufacturing broadly
- LinkedIn data collected without login — full posting text not always visible
- Indeed national searches incomplete due to verification block
- No primary data (interviews, surveys) collected in this phase
- Single-coder coding; inter-rater reliability not yet established
- Recommendation: supplement with A3 Robotics / IFR workforce reports
  and NIST MEP WA state data in a later iteration

## Sources to Search (remaining)
- Washington State Workforce Training & Education Coordinating Board
- DOL / BLS occupational outlook for robotics technicians
- NSF / NIST manufacturing reports
- Industry surveys (IFR, A3 Robotics)
- ASEE PEER: industry-need-driven curriculum papers
- WWU industry advisory board (if accessible)

## Output Format
- Skill category taxonomy (what cobots are used for)
- Frequency / priority of each skill in industry
- Gap analysis: what is taught vs what is needed
- Table ready for SLO mapping (Phase 3)

## Status
Active — initial data collected and synthesized 2026-12-08
