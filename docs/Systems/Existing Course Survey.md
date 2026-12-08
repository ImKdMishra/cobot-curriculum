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

## Status
Planned — no data collected yet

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
