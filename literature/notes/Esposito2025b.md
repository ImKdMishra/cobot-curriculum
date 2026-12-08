---
project: cobot-curriculum
type: literature
date: 2026-12-08
status: partial
tags: [cobot-curriculum, literature, ABET, accreditation, robotics-education, program-criteria]
git_commit: 18e58e5
---
# Esposito2025b — ABET's New Accreditation Criteria for Robotics and Mechatronics Engineering: A Summary [Industry Activities]

**Full citation:**
Esposito, J. M. (2025). ABET's New Accreditation Criteria for Robotics and Mechatronics
Engineering: A Summary [Industry Activities]. *IEEE Robotics & Automation Magazine*.
Published online 10 September 2025. IEEE Xplore document 11157807.
(Volume, issue, pages and DOI not yet verified.)

**Source:** Found in the curriculum-design methods search (2026-12-08).
**Access status:** ⚠ **Full text NOT read.** IEEE Xplore refused automated access (the PDF
link returned HTTP 418 and the document page returned no content). Only the magazine web
page's introduction was read:
https://ramagazine.ieee.org/2025/09/10/abets-new-accreditation-criteria-for-robotics-and-mechatronics-engineering-a-summary-industry-activities/
**To do:** download the PDF through WWU library IEEE Xplore access and complete this note.

**Primary source used instead:** ABET, *Criteria for Accrediting Engineering Programs,
Effective for Reviews during the 2025–2026 Accreditation Cycle*. The PDF was downloaded and
read in full for this note: https://www.abet.org/2025-2026_eac_criteria/
All criteria wording below is quoted verbatim from that document, not from Esposito.

## What it found (from the readable introduction)
- In the 2024–2025 cycle, ABET added program criteria for robotics and mechatronics
  engineering degree programs for the first time.
- The column covers the accreditation landscape before 2024, the motivation for and impact of
  the new criteria, and practical considerations for the "50-plus degree programs" now
  subject to them.
- Context from the same author (Esposito2025a, ASEE 2025): before these criteria,
  robotics-titled programs had no discipline-specific criteria and had to satisfy only the
  general criteria.

## The new field-specific criteria (verbatim, ABET 2025–2026 EAC Criteria, p. 37)
**Section title:** "Mechatronics, Robotics, and Similarly Named Engineering Programs". This is
one combined section, with no separate robotics criteria.
**Societies:** Co-Lead Societies: ASME and IEEE. Cooperating Societies: CSAB, Society of
Manufacturing Engineers.
**Applicability:** "These program criteria apply to engineering programs that include
'mechatronics', 'robotics', or similar modifiers in their titles."

**1. Curriculum.** "The structure of the curriculum must provide both breadth and depth across
the range of engineering topics implied by the title of the program. The curriculum must include:
- a. Differential calculus, integral calculus, differential equations, linear algebra, and
  calculus-based physics
- b. Engineering topics including mechanical systems, electronic circuits, control systems,
  and computer science, as well as the application of sensors, actuators, and embedded
  controllers
- c. Modeling, analysis, and design of systems or processes that integrate hardware and
  software to control mechanical systems"

**2. Faculty.** "The program must demonstrate that faculty members responsible for
upper-level courses in engineering topics are maintaining currency in their specialty area(s)."

The criteria do **not** mention safety, safety standards, human-robot interaction,
collaborative robots, or force control.

## How they differ from the seven generic EAC student outcomes
| | Criterion 3 Student Outcomes (1)–(7) | Mechatronics/Robotics Program Criteria |
|---|---|---|
| **Applies to** | Every EAC-accredited program | Only programs whose **title** includes "mechatronics", "robotics" or similar |
| **Type** | Graduate **abilities** (performance outcomes) | **Curricular content** inputs (what the curriculum must include) and faculty currency |
| **Specificity** | Discipline-neutral and deliberately broad | Names specific math (linear algebra, DEs) and engineering topics (controls, sensors/actuators, embedded controllers, hardware–software integration) |
| **Assessment** | Must be assessed and evaluated for attainment (Criterion 4) | Demonstrated through curriculum coverage; no separate outcome assessment |
| **Relationship** | Program criteria add to the general criteria; they do not replace SOs 1–7. "Overlapping requirements need to be satisfied only once." | |

In short, the program criteria answer *"what must the curriculum cover?"*, while SOs 1–7
answer *"what must graduates be able to do?"*. A course is mapped to SOs; a curriculum is
checked against program criteria.

## What this means for our SLO mapping (docs/Systems/ABET SLO Framework.md)
1. **The mapping target does not change.** SOs 1–7 stay the outcomes we map to. The program
   criteria are not new SLOs and cannot replace the Primary/Secondary SLO columns.
2. **The program criteria apply only by program title.** They bind WWU only if the elective
   serves a degree titled mechatronics/robotics or similar. **Open item:** confirm which WWU
   program(s) will list the elective and their exact titles. If none qualifies, the criteria
   are still a useful external content benchmark, but not a requirement.
3. **Add a "Program-criteria element" column to the mapping table (recommended).** Most of
   our topics already sit inside criteria 1b and 1c:
   - 1b *control systems / sensors, actuators*: Topics 3–4 (force and impedance control),
     Topic 9 (vision and sensing)
   - 1c *hardware–software integration to control mechanical systems*: Topics 6, 7 and 10
     (programming, tool configuration, cell commissioning)
   - 1a *linear algebra, DEs*: Topics 1–2 (2DOF dynamics, homogeneous transforms)

   This lets a robotics/mechatronics-titled program cite the course as evidence of program
   criteria coverage.
4. **Supports our Pillar 2 (technical necessity) argument.** The new robotics criteria are
   silent on safety, HRC and cobots, just as job postings under-specify them (CQ1 finding 2).
   Collaborative-robot competencies therefore cannot be justified by accreditation alone.
   Our justification must rest on technical necessity plus SO 2 ("public health, safety, and
   welfare") and SO 4.
5. **Criterion 5d hook for safety standards.** The general curriculum criterion requires a
   culminating design experience that "incorporates appropriate engineering standards and
   multiple constraints." Our ISO 10218 / ISO/TS 15066 content (Topic 5) is a natural
   standards input to capstone design, strengthening the SO 2 and SO 4 mappings.
6. **⚠ Wording discrepancy found.** The 2025–2026 Criterion 3 text differs from the "exact
   wording, 2019" in our framework doc:
   - SO 4: "…make informed judgments, **which must consider** the impact…" (our doc: "with
     consideration of the impact…")
   - SO 5: "…create a **collaborative environment**…" (our doc: "collaborative **and
     inclusive** environment")

   The framework doc and any paper text should quote the current criteria edition and name
   the cycle. *Not changed yet; flagged for decision.*

## Why it matters for this project
1. Defines what "robotics engineering" means to ABET as of 2024–25, the external benchmark
   for CQ2.
2. Helps position the paper: the course can be presented as contributing to the new program
   criteria (1b, 1c) while covering collaboration content the criteria omit.
3. Citable in the Introduction or the SLO Mapping section as current accreditation context.

## Gaps relative to our course
- The criteria are program-level content requirements, with no course-level guidance.
- No safety, HRC, cobot or force-control content (our Pillar 2 fills this).
- Esposito's own analysis (motivation, impact, practical advice) is **not yet captured**
  because the full text is pending.

## Draft citation sentence for paper
"In the 2024–2025 accreditation cycle ABET introduced, for the first time, program criteria
for mechatronics, robotics, and similarly named engineering programs \cite{Esposito2025b},
requiring curricular coverage of control systems, sensors, actuators, and embedded
controllers, and the design of systems that integrate hardware and software to control
mechanical systems \cite{ABET2025}; notably, the criteria are silent on safety and
human-robot collaboration."
