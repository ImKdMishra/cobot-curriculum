---
project: cobot-curriculum
type: system
date: 2026-12-05
status: planned
tags: [cobot-curriculum, existing-courses, system]
related:
  - "[[Industry Needs Assessment]]"
  - "[[ABET SLO Framework]]"
git_commit: b48df24
---
# System: Existing Course Survey

## Purpose
Survey existing cobot and HRI university courses to understand what others have
built and what SLO-to-content mapping they used (addresses CQ3).

## Search Targets
- ASEE PEER: "collaborative robotics" OR "cobot" in course title/description
- IEEE Xplore: human-robot interaction education, robotics curriculum
- Google Scholar: "cobot course university" "HRI course"
- Direct outreach to known robotics education programs if needed

## Data to Collect per Course
- Institution and program
- Course level (junior / senior / grad)
- Hardware platform used
- Topics covered
- SLOs stated (if any)
- Lab structure
- Paper or syllabus reference

## Cobot Application Domains (Factor B)

Survey of real cobot deployments (2010–2026) to ground course content in what cobots
actually do. Full entries, verification levels and references are in
`projects/cobot-curriculum/data/cobot-applications-survey.md`.

Legend:
- ✔ = scholarly or agency source read directly
- ◐ = vendor or trade case read directly (self-reported results)
- ○ = search summary only (lead)

HRI types follow the levels in Matheson et al. (2019): coexistence, synchronised,
cooperation, collaboration.

| Sector — Task | Control strategy | HRI type | Key technical requirements | Course topic | Ref. |
|---|---|---|---|---|---|
| Metal/machining — CNC machine tending | Position + machine I/O | Supervisory / sequential | Gripper & fixture, tray frames, I/O handshake, unfenced safety config | 6, 7, 10 | ◐ FME Feinmechanik (UR5/UR10); ◐ Raymath (IFR 2024) |
| Metal fabrication — Arc welding (MIG/TIG) | Position/path | Sequential | Torch TCP calibration, work-object frames, task risk assessment | 2, 6, 7, 5 | ◐ Healy 2024 (AWS); ◐ Raymath |
| Food & beverage — End-of-line palletizing | Position (pattern) | Supervisory | Payload/CoG, vacuum EOAT, reach & cycle time | 7, 6, 8, 10 | ◐ Cascade Coffee, 6× UR10e (Food Eng. 2024) |
| Automotive supplier — Lifting + hold-for-inspection | Position + **PFL** (speed reduced to meet force limits) | **Simultaneous** | Body-region force limits, risk assessment, speed–safety trade-off | 5, 8 | ✔ EU-OSHA ID1 (2023) |
| Automotive supplier — Sewing + seam QC | Position/path | Sequential | Path accuracy, custom EOAT, in-line inspection | 6, 7, 9 | ✔ EU-OSHA ID5 (2023) |
| General mfg. — Assembly support + AGVs | Position | Simultaneous | Risk assessment (forces, squeezing), training, logistics integration | 5, 8, 10 | ✔ EU-OSHA ID4 (2023) |
| Electronics — PCB test handling | Position + scanner/tester I/O | Supervisory | Gripper, ID scanning, pass/fail logic | 6, 9, 10 | ◐ Sennheiser UR5 (ASSEMBLY 2025) |
| Electronics/assembly — Screwdriving | Position + tool torque/angle | Sequential / cooperation | Feeder & tool integration, hole localization, torque logging | 7, 2, 3, 5 | ○ UR / Robotiq cases |
| Finishing — Sanding, polishing, deburring | **Explicit force control** (outer force loop) | Supervisory | F/T sensing, force-loop tuning, settling & force error | **3**, 4, 2 | ✔ Pérez Ubeda 2020 (UR3); ✔ Gadringer 2022 (UR10e) |
| Aerospace — Drilling, sealing, fastening | Position + **clamping-force control** + passive normalization; perception monitoring | Simultaneous (no barrier) | ~0.2 mm accuracy, ~0.3° normality, EOAT design, registration | 2, 3, 7, 8, 5 | ✔ Lettera & Natale 2024; ✔ Kazemiesfahani 2025 (UR10e) |
| HMLV — Precision collaborative assembly | Not specified | Simultaneous | Sub-cm precision, flexibility | 8, 10 | ✔ Chen et al. 2022 (arXiv) |
| Cross-sector — Contact-rich assembly, hand guiding | **Impedance / admittance** (variable impedance) | Collaboration | Torque/F-T sensing, gain selection, PFL during contact | **4**, 3, 5 | ✔ Ghanbarzadeh & Najafi 2023; ✔ Matheson 2019 |
| Cross-sector — Shared workspace | **SSM** (protective separation distance) | Cooperation | Scanners/vision, stopping time & distance, validation | 5, 8, 1 | ✔ Marvel & Norcross (RCIM 44, 2016) |
| Life sciences — Lab/clinical sample handling | Position + instrument integration | Coexistence | Small-payload precision, instrument & scheduling integration | 6, 10 | ◐ UR blog 2023 (Gentofte UR5e; Labman UR3e) |
| Automotive — Vision-guided inspection | Position + 2D/3D vision | Supervisory | Hand-eye calibration, inspection poses | 9, 2 | ○ Bilstein, Kibele, TrueLight |

### Implications for Course Content (summary)
| Application domain | Technical skill required | Course topic |
|---|---|---|
| Finishing; contact-rich assembly; aerospace clamping | Force and impedance control, F/T sensing, gain tuning | 3 Force control; 4 Impedance control |
| Lifting/hold-for-inspection; shared-workspace cells | PFL body-region limits, SSM separation distance, stopping behaviour, risk assessment | 5 HRC safety; 8 Workspace design; 1 Dynamics |
| Machine tending; palletizing; welding; PCB test | TCP/payload setup, EOAT, machine I/O handshakes, commissioning | 2 Frames & TCP; 6 Programming; 7 Payload & tooling; 10 Commissioning |
| Inspection; PCB ID; seam QC | Vision/sensor integration, hand-eye calibration | 9 Machine vision & sensing |

Key takeaways:
1. **Force and impedance control are the most demanding and most cobot-specific
   requirements.** Published finishing experiments give a ready SLO 6 lab template: measure
   force error and settling time vs. gains.
2. **Safety is quantitative.** PFL limits depend on body region; speed must be traded against
   force; SSM distance depends on stopping time. Topic 5 needs a calculation lab.
3. **Most deployments are coexistence/sequential, using position control plus integration.**
   Digital-I/O handshaking belongs in Topic 6 or 10 even with PLCs out of scope.
4. **Check the standards baseline.** ISO 10218-2:2025 is cited in Haghighi et al. (2025);
   verify whether ISO/TS 15066 content is now folded into ISO 10218.

## Status
Planned — existing-course data (CQ3) not yet collected. Factor B (industrial application
domains) added 2026-12-08.

## HRI Trends and Future Directions (Factor C)
*Added 2026-12-08. Full data: `projects/cobot-curriculum/data/hri-trends-survey.md`.*

We surveyed twelve HRI and cobot trends from 2020–2026 and cross-referenced each
against the Factor A job-posting sample (N = 25). References were found through
search results and abstracts; full texts are still to be read before citation.

| Trend | Maturity | Factor A (n/25) | Course relevance |
|-------|----------|-----------------|------------------|
| Integrated collaborative safety (ISO 10218:2025 absorbs ISO/TS 15066) | Mainstream | C 12; J 5 | Core |
| F/T sensing and impedance/force control | Mainstream (built-in) / early (learned) | J 5; force 4 | Core (basic) / elective |
| Vision-guided cobots, AI perception | Mainstream / early (deep learning) | H 12; DL 4 | Core (vision) / elective |
| Simulation, OLP, digital twin, virtual commissioning | Mainstream (OLP) / early (DT) | F 10; DT/VC 3 | Core (OLP) / elective (DT) |
| High-mix, low-volume flexible automation | Mainstream | I 8; E 8; G 15 | Core (framing) |
| Learning from demonstration | Mainstream (freedrive) / early | IL 2; K 5 | Elective |
| ROS 2 / MoveIt 2 | Mainstream R&D | 4 | Elective |
| Foundation models, VLA, Physical AI | Research → early industry | 3 | Future course |
| Human-centric HRC (ergonomics, intent, trust) | Research | 0 | Elective (ergonomics) / future |
| LLM / natural-language interfaces | Research | 0 | Future course |
| AR/XR interfaces | Research → early | 0 | Future course |
| Mobile manipulation | Early industry | AMR 4; MM 1 | Future course |

**Course-ready (first offering):** collaborative safety under ISO 10218:2025;
force/compliant control; vision-guided manipulation; offline programming and
simulation; high-mix, low-volume application design as the theme of the labs.

**Future directions (paper section plus one survey lecture):** VLA and Physical AI,
LLM interfaces, AR/XR, human-centric digital twins, intention prediction, mobile
manipulation.

**Implications for course comparisons (CQ3):** When existing courses are surveyed,
code whether each one includes the elective and future topics above. This shows
whether peer courses lead or lag industry demand.

**Key finding:** Research reviews emphasize human-centric, AI-driven collaboration
(Industry 5.0), yet 0/25 postings ask for ergonomics, trust, LLM, or AR skills.
Robot-learning demand is real but concentrated: 3/25 postings, all WA engineer roles.
The CQ5 framework should include a periodic trend rescan (about every 2 years) to move
topics from future to elective to core.
