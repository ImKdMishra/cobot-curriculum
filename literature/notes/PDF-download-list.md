---
project: cobot-curriculum
type: infrastructure
date: 2026-12-08
tags: [cobot-curriculum, literature, downloads]
---
# PDF Download List — Curriculum Design Methods

Download these PDFs and save to literature/pdfs/
Then run: python run_research.py --task index_library
in C:\Research_hub\llm-research-agent\

**Sources:** `literature/notes/curriculum-design-methods-search.md` (Groups A–C),
`projects/cobot-curriculum/data/hri-trends-survey.md` (Factor C) and
`projects/cobot-curriculum/data/cobot-applications-survey.md` (Factor B).

**Link check (2026-12-08):**
- Every "Direct PDF" link below returned HTTP 200 with `application/pdf` to an automated
  request, except where a note says otherwise.
- DOIs were confirmed to resolve through the doi.org handle API. PEER DOIs that were not
  listed in the search note were looked up in Crossref.
- **Exception:** IEEE Xplore (Esposito2025b) blocks automated requests, so its open-access
  status could not be checked.
- PMC's PDF link for Ajaykumar2023 returned an HTML page, so the PLOS ONE link is given
  instead.

**Summary:** 20 papers (P1 = 8, P2 = 7, P3 = 5). 19 have a direct free PDF link that was
checked. 1 (Esposito2025b) probably needs WWU Library access. 5 come from the
Factor B/C surveys.

---

## Priority 1 — Must read (directly relevant to course design methodology)

### Djuric2017 — Hands-on cobot curriculum
**Full title:** Hands-on Learning Environment and Educational Curriculum on Collaborative Robotics
**Authors:** Ana Djuric, Jeremy Lewis Rickli, Vukica M. Jovanovic, Daniel Foster
**Year:** 2017 | **Venue:** ASEE Annual Conference & Exposition, Columbus, OH
**Why priority 1:** It is the closest prior cobot curriculum, and its content came from vendors rather than a systematic needs analysis. That gap is the one our paper fills (CQ3).
**Access:**
  - Direct PDF: https://peer.asee.org/hands-on-learning-environment-and-educational-curriculum-on-collaborative-robotics.pdf
  - DOI: https://doi.org/10.18260/1-2--28428
  - WWU Library: Search "Hands-on Learning Environment and Educational Curriculum on Collaborative Robotics" on https://library.wwu.edu
  - ASEE PEER: https://peer.asee.org/hands-on-learning-environment-and-educational-curriculum-on-collaborative-robotics
**Filename to save as:** Djuric2017-cobot-curriculum.pdf

### Stanton2015 — Academic needs assessment for course design
**Full title:** Academic Needs Assessment to Inform Course and Program Design: A Hybrid Vehicle Engineering Program as a Case Study
**Authors:** Ken C. Stanton, Thomas H. Bradley
**Year:** 2015 | **Venue:** ASEE Annual Conference & Exposition
**Why priority 1:** It is the closest methodological analog to CQ1: an industry needs assessment that produces ranked topics, which become learning objectives.
**Access:**
  - Direct PDF: https://peer.asee.org/academic-needs-assessment-to-inform-course-and-program-design-a-hybrid-vehicle-engineering-program-as-a-case-study.pdf
  - DOI: https://doi.org/10.18260/p.23478
  - WWU Library: Search "Academic Needs Assessment to Inform Course and Program Design" on https://library.wwu.edu
  - ASEE PEER: https://peer.asee.org/academic-needs-assessment-to-inform-course-and-program-design-a-hybrid-vehicle-engineering-program-as-a-case-study
**Filename to save as:** Stanton2015-needs-assessment.pdf

### Hochstein2000 — DACUM for industrial involvement in curriculum design
**Full title:** DACUM…A Tool for Documenting Industrial Involvement in Curriculum Design
**Authors:** Deborah J. Hochstein, John I. Hochstein
**Year:** 2000 | **Venue:** ASEE Annual Conference & Exposition (Session 2266)
**Why priority 1:** It is the canonical DACUM reference in engineering education and the main established alternative to our job-posting method (CQ1, CQ5).
**Access:**
  - Direct PDF: https://peer.asee.org/8257.pdf
  - DOI: https://doi.org/10.18260/1-2--8257
  - WWU Library: Search "DACUM A Tool for Documenting Industrial Involvement in Curriculum Design" on https://library.wwu.edu
  - ASEE PEER: https://peer.asee.org/8257
**Filename to save as:** Hochstein2000-DACUM.pdf

### Ajaykumar2023 — Curricula for kinesthetic cobot programming
**Full title:** Curricula for Teaching End-Users to Kinesthetically Program Collaborative Robots
**Authors:** Gopika Ajaykumar, Gregory D. Hager, Chien-Ming Huang
**Year:** 2023 | **Venue:** PLOS ONE 18(12): e0294786
**Why priority 1:** It is the only controlled study of how to teach cobot programming on UR hardware, so it bears directly on the lecture/lab balance (CQ4).
**Access:**
  - Direct PDF: https://journals.plos.org/plosone/article/file?id=10.1371/journal.pone.0294786&type=printable
  - DOI: https://doi.org/10.1371/journal.pone.0294786
  - WWU Library: Search "Curricula for Teaching End-Users to Kinesthetically Program Collaborative Robots" on https://library.wwu.edu
  - ASEE PEER: n/a
**Filename to save as:** Ajaykumar2023-kinesthetic-curricula.pdf

### Esposito2025b — ABET robotics & mechatronics criteria
**Full title:** ABET's New Accreditation Criteria for Robotics and Mechatronics Engineering: A Summary [Industry Activities]
**Authors:** Joel M. Esposito
**Year:** 2025 | **Venue:** IEEE Robotics & Automation Magazine (column)
**Why priority 1:** It summarizes ABET's first robotics and mechatronics program criteria, which our SLO mapping must check (CQ2).
**Access:**
  - Direct PDF: https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11157807 (IEEE lists it as open access; this was **not confirmed** because Xplore blocks automated requests. If a paywall appears, use WWU Library.)
  - DOI: https://doi.org/10.1109/MRA.2025.3584823
  - WWU Library: Search "ABET's New Accreditation Criteria for Robotics and Mechatronics Engineering" on https://library.wwu.edu
  - ASEE PEER: n/a
**Filename to save as:** Esposito2025b-ABET-robotics-criteria.pdf

### Ciocci2003 — DACUM-style program assessment
**Full title:** Engineering and Engineering Technology Program Assessments — DACUM Style
**Authors:** Richard Ciocci
**Year:** 2003 | **Venue:** ASEE Annual Conference & Exposition, Nashville, TN
**Why priority 1:** It shows step by step how DACUM duties and tasks are converted into outcomes, which is the same "industry need → outcome" step our ABET SLO mapping performs.
**Access:**
  - Direct PDF: https://peer.asee.org/11482.pdf
  - DOI: https://doi.org/10.18260/1-2--11482
  - WWU Library: Search "Engineering and Engineering Technology Program Assessments DACUM Style" on https://library.wwu.edu
  - ASEE PEER: https://peer.asee.org/11482
**Filename to save as:** Ciocci2003-DACUM-assessment.pdf

### Lima2026 — Industry survey to student outcomes
**Full title:** Developing the Student Outcomes for the Mechanical Engineering Course Curriculum Redesign: A Survey with Industry for Mapping the Competencies Wanted for the Next Generation of Engineers
**Authors:** João de Sá Brasil Lima, Vanessa Seriacopi, Bruno Galelli Chieregatti, Marcelo Otávio dos Santos, Ed Claudio Bordinassi
**Year:** 2026 | **Venue:** ASEE Annual Conference & Exposition
**Why priority 1:** It is a current, explicit pipeline from an employer survey to written student outcomes, with ABET framing (CQ1 → CQ2).
**Access:**
  - Direct PDF: https://peer.asee.org/58808.pdf
  - DOI: https://doi.org/10.18260/1-2--58808
  - WWU Library: Search "Developing the Student Outcomes for the Mechanical Engineering Course Curriculum Redesign" on https://library.wwu.edu
  - ASEE PEER: https://peer.asee.org/58808
**Filename to save as:** Lima2026-industry-survey-outcomes.pdf

### Mohammed2022 — Backward design for a new course
**Full title:** Designing a New Course Using Backward Design
**Authors:** Jaby Mohammed, Klaus Schmidt, Jeritt Williams
**Year:** 2022 | **Venue:** ASEE Annual Conference & Exposition
**Why priority 1:** It is a worked engineering example of backward design, the course-level method our six-step SLO mapping follows.
**Access:**
  - Direct PDF: https://peer.asee.org/41806.pdf
  - DOI: https://doi.org/10.18260/1-2--41806
  - WWU Library: Search "Designing a New Course Using Backward Design" on https://library.wwu.edu
  - ASEE PEER: https://peer.asee.org/41806
**Filename to save as:** Mohammed2022-backward-design.pdf

---

## Priority 2 — Should read (relevant to course content or background)

### Chitikeshi2020 — Robotics technology curriculum from industry input
**Full title:** Curriculum Development for Robotics Technology Program
**Authors:** Sanjeevi Chitikeshi, Shirshak K. Dhali, Betsey Odell, Vukica M. Jovanovic, Cheng Y. Lin
**Year:** 2020 | **Venue:** ASEE Annual Conference & Exposition
**Why priority 2:** It is a robotics example that combines an industry survey, site visits and a curriculum review, mirroring our CQ1 + CQ3 pairing at the technician tier.
**Access:**
  - Direct PDF: https://peer.asee.org/curriculum-development-for-robotics-technology-program.pdf
  - DOI: https://doi.org/10.18260/1-2--34365
  - WWU Library: Search "Curriculum Development for Robotics Technology Program" on https://library.wwu.edu
  - ASEE PEER: https://peer.asee.org/curriculum-development-for-robotics-technology-program
**Filename to save as:** Chitikeshi2020-robotics-tech-curriculum.pdf

### Satyala2025 — Industry-driven robotics engineering degree
**Full title:** Work-in-Progress: Development of a New Robotics Engineering Degree in Response to Industry Needs
**Authors:** Nikhil Satyala, Rachael Wagner, Tareq A. Daher, Carl A. Nelson, Mark R. Riley, Raycelle C. C. Garcia
**Year:** 2025 | **Venue:** ASEE Annual Conference & Exposition
**Why priority 2:** It is a recent industry-driven robotics program built to meet the new ABET robotics criteria (CQ2, CQ5).
**Access:**
  - Direct PDF: https://peer.asee.org/57525.pdf
  - DOI: https://doi.org/10.18260/1-2--57525
  - WWU Library: Search "Development of a New Robotics Engineering Degree in Response to Industry Needs" on https://library.wwu.edu
  - ASEE PEER: https://peer.asee.org/57525
**Filename to save as:** Satyala2025-robotics-degree.pdf

### Hicks2016 — Operationalizing ABET outcomes in self-studies
**Full title:** Exploring ABET Self-Studies: A Look at Pedagogy, Assessment, and Evaluation of Life-Long Learning
**Authors:** Nathan M. Hicks, Richard J. Aleong
**Year:** 2016 | **Venue:** ASEE Annual Conference & Exposition
**Why priority 2:** It supports our step of turning ABET's deliberately vague outcomes into competency statements (CQ2).
**Access:**
  - Direct PDF: https://peer.asee.org/26841.pdf
  - DOI: https://doi.org/10.18260/p.26841
  - WWU Library: Search "Exploring ABET Self-Studies" on https://library.wwu.edu
  - ASEE PEER: https://peer.asee.org/26841
**Filename to save as:** Hicks2016-ABET-self-studies.pdf

### Matheson2019 — HRC in manufacturing review (Factor B)
**Full title:** Human–Robot Collaboration in Manufacturing Applications: A Review
**Authors:** Eloise Matheson, Riccardo Minto, Emanuele G. G. Zampieri, Maurizio Faccio, Giulio Rosati
**Year:** 2019 | **Venue:** Robotics (MDPI) 8(4):100
**Why priority 2:** It is the baseline review behind the Factor B coexistence/cooperation/collaboration vocabulary and its catalog of control approaches.
**Access:**
  - Direct PDF: https://www.mdpi.com/2218-6581/8/4/100/pdf
  - DOI: https://doi.org/10.3390/robotics8040100
  - WWU Library: Search "Human–Robot Collaboration in Manufacturing Applications: A Review" on https://library.wwu.edu
  - ASEE PEER: n/a
**Filename to save as:** Matheson2019-HRC-manufacturing-review.pdf

### Haghighi2025 — Cobot safety bibliometric review (Factors B & C)
**Full title:** A comprehensive review and bibliometric analysis on collaborative robotics for industry: safety emerging as a core focus
**Authors:** Aida Haghighi, Morteza Cheraghi, Jérôme Pocachard, Valérie Botta-Genoulaz, Sabrina Jocelyn, Hamidreza Pourzarei
**Year:** 2025 | **Venue:** Frontiers in Robotics and AI 12
**Why priority 2:** Both surveys cite it to show that safety is the central research focus and that ISO 10218-2:2025 is the current baseline, which frames the core safety topic.
**Access:**
  - Direct PDF: https://www.frontiersin.org/articles/10.3389/frobt.2025.1605682/pdf
  - DOI: https://doi.org/10.3389/frobt.2025.1605682
  - WWU Library: Search "comprehensive review and bibliometric analysis on collaborative robotics for industry" on https://library.wwu.edu
  - ASEE PEER: n/a
**Filename to save as:** Haghighi2025-cobot-safety-review.pdf

### Williams2023 — Industrial cobot lab
**Full title:** Development of an Industrial Cobot Lab to Support Next-Generation Applied Engineering Technologists (listed on PEER/Crossref as "Development of a Cobot Lab to Support Next-Generation Applied Engineering Technology")
**Authors:** Jeritt Williams
**Year:** 2023 | **Venue:** ASEE Annual Conference & Exposition
**Why priority 2:** It describes a cobot-vs-industrial-robot lab redesign and reports evidence that lead-through teaching speeds up skill acquisition (CQ3, CQ4).
**Access:**
  - Direct PDF: https://peer.asee.org/development-of-a-cobot-lab-to-support-next-generation-applied-engineering-technology.pdf
  - DOI: https://doi.org/10.18260/1-2--43106
  - WWU Library: Search "Development of a Cobot Lab to Support Next-Generation Applied Engineering Technology" on https://library.wwu.edu
  - ASEE PEER: https://peer.asee.org/development-of-a-cobot-lab-to-support-next-generation-applied-engineering-technology
**Filename to save as:** Williams2023-cobot-lab.pdf

### Esposito2025a — Robotics education decade review
**Full title:** Curricular Lessons Learned in Robotics Education: A Decade in Review
**Authors:** Joel M. Esposito, Jenelle Armstrong Piepmeier
**Year:** 2025 | **Venue:** ASEE Annual Conference & Exposition
**Why priority 2:** It gives the accreditation and hiring landscape for robotics curricula and points to a large roboticist survey that could serve as secondary data for CQ1.
**Access:**
  - Direct PDF: https://peer.asee.org/curricular-lessons-learned-in-robotics-education-a-decade-in-review.pdf
  - DOI: https://doi.org/10.18260/1-2--56188
  - WWU Library: Search "Curricular Lessons Learned in Robotics Education" on https://library.wwu.edu
  - ASEE PEER: https://peer.asee.org/curricular-lessons-learned-in-robotics-education-a-decade-in-review
**Filename to save as:** Esposito2025a-robotics-education-decade.pdf

---

## Priority 3 — Optional (useful but not essential for first draft)

### Jovanovic2017 — DACUM for marine mechatronics technicians
**Full title:** Developing a Curriculum for Marine Mechatronics Technicians
**Authors:** Vukica M. Jovanovic, Petros J. Katsioloudis, Ana Djuric, Mileta Tomovic, Thomas B. Stout
**Year:** 2017 | **Venue:** ASEE Annual Conference & Exposition
**Why priority 3:** It is a recent DACUM application in automation and mechatronics. It adds a second DACUM example once Hochstein2000 and Ciocci2003 are read.
**Access:**
  - Direct PDF: https://peer.asee.org/28129.pdf
  - DOI: https://doi.org/10.18260/1-2--28129
  - WWU Library: Search "Developing a Curriculum for Marine Mechatronics Technicians" on https://library.wwu.edu
  - ASEE PEER: https://peer.asee.org/28129
**Filename to save as:** Jovanovic2017-marine-mechatronics-DACUM.pdf

### Fila2022 — The course as a design object
**Full title:** An Engineering Course as a Design Object
**Authors:** Nicholas Fila, Corey Schimpf
**Year:** 2022 | **Venue:** ASEE Annual Conference & Exposition
**Why priority 3:** It is theoretical framing for CQ5 on stating the assumptions of the chosen course-design model. It matters more for the discussion section than the first draft.
**Access:**
  - Direct PDF: https://peer.asee.org/an-engineering-course-as-a-design-object.pdf
  - DOI: https://doi.org/10.18260/1-2--41745
  - WWU Library: Search "An Engineering Course as a Design Object" on https://library.wwu.edu
  - ASEE PEER: https://peer.asee.org/an-engineering-course-as-a-design-object
**Filename to save as:** Fila2022-course-design-object.pdf

### AbuDakka2020 — Variable impedance control review (Factor C)
**Full title:** Variable Impedance Control and Learning—A Review
**Authors:** Fares J. Abu-Dakka, Matteo Saveriano
**Year:** 2020 | **Venue:** Frontiers in Robotics and AI 7
**Why priority 3:** It is the background reference for the core force/impedance topic and the variable-impedance elective. It is lecture content, not methodology.
**Access:**
  - Direct PDF: https://www.frontiersin.org/articles/10.3389/frobt.2020.590681/pdf
  - DOI: https://doi.org/10.3389/frobt.2020.590681
  - WWU Library: Search "Variable Impedance Control and Learning A Review" on https://library.wwu.edu
  - ASEE PEER: n/a
**Filename to save as:** AbuDakka2020-variable-impedance-review.pdf

### PerezUbeda2020 — Cobot force-control loop for sanding (Factor B)
**Full title:** Behavioural Study of the Force Control Loop Used in a Collaborative Robot for Sanding Materials
**Authors:** Rodrigo Pérez Ubeda, Santiago C. Gutiérrez Rubert, Ranko Zotovic Stanisic, Ángel Perles Ivars
**Year:** 2020 (vol. 2021) | **Venue:** Materials (MDPI) 14(1):67
**Why priority 3:** It is a ready-made design for the force-control lab (force error and settling time versus gains). It is useful when writing lab handouts.
**Access:**
  - Direct PDF: https://www.mdpi.com/1996-1944/14/1/67/pdf
  - DOI: https://doi.org/10.3390/ma14010067
  - WWU Library: Search "Behavioural Study of the Force Control Loop Used in a Collaborative Robot for Sanding Materials" on https://library.wwu.edu
  - ASEE PEER: n/a
**Filename to save as:** PerezUbeda2020-cobot-sanding-force-control.pdf

### Barekatain2024 — LfD roadmap for manufacturing (Factor C)
**Full title:** A Practical Roadmap to Learning from Demonstration for Robotic Manipulators in Manufacturing
**Authors:** Alireza Barekatain, Hamed Habibi, Holger Voos
**Year:** 2024 | **Venue:** arXiv:2406.07678 (later published in Robotics, MDPI; journal details not verified)
**Why priority 3:** It supports the freedrive → DMP elective module. It is not needed for the methodology paper's first draft.
**Access:**
  - Direct PDF: https://arxiv.org/pdf/2406.07678
  - DOI: https://doi.org/10.48550/arXiv.2406.07678
  - WWU Library: Search "A Practical Roadmap to Learning from Demonstration for Robotic Manipulators in Manufacturing" on https://library.wwu.edu
  - ASEE PEER: n/a
**Filename to save as:** Barekatain2024-LfD-roadmap.pdf

---

## Not listed (available in the search note if needed)
Ertekin2024, Dalton2026, Mayar2016, Liu2023, Berry2015, Gennert2013, Jenkins2023 and
Baek2026 all have free PEER/arXiv PDFs. Gadringer2022 (*Mechanical Sciences*, open access)
pairs with PerezUbeda2020. Marvel2016 (RCIM, SSM) is paywalled, so it needs WWU Library.
The UR5e workforce paper from Robert Morris University (ASEE 2026, unverified lead) should
be added once nemo.asee.org is reachable.
