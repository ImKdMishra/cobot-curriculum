---
project: cobot-curriculum
type: infrastructure
date: 2026-12-08
tags: [cobot-curriculum, literature, downloads, asee-peer]
---
# PDF Download List — ASEE PEER Search Results

Download these PDFs and save to literature/pdfs/
Then run: python run_research.py --task index_library
in C:\Research_hub\llm-research-agent\

## Sources
Built from every paper row in three llm-research-agent result pages
(`C:\Research_hub\llm-research-agent\outputs\asee\`):

| File | Query | Rows |
|---|---|---|
| `2026-12-02_22-46_engineering-education-curriculum-assessm.html` | engineering education curriculum assessment | 24 |
| `2026-12-05_20-00_engineering-education-robotics-cobot.html` | engineering education robotics cobot | 23 |
| `2026-12-08_15-35_collaborative-robotics-curriculum-course.html` | collaborative robotics curriculum course | 68 |

**Totals:** 115 rows. Djuric2017 appears twice, so there are **114 unique papers**.
- **110 have a confirmed numeric PEER ID.**
  - Priority 1: 14
  - Priority 2: 18
  - Priority 3: 78
- **4 have no confirmed ID** (see the end of this file).

## How IDs were confirmed (2026-12-08)
1. **Finding a candidate ID.** It was taken from a `peer.asee.org/<ID>.pdf` link where the
   results page had one. Otherwise it was taken from the final number of the paper's
   `10.18260/…` DOI.
2. **Slug-only links.** Two papers had only a text-slug PEER link: Rea2021 and Zilouchian2025.
   Their DOI was looked up in Crossref first, and the ID was taken from that DOI.
3. **Checking the ID.** Every candidate `https://peer.asee.org/<ID>.pdf` was downloaded. The
   paper's title was then matched against the text of the PDF's first two pages. All 110 IDs
   listed here returned a PDF whose title matched, with one exception: **Johnson2004** (flagged
   in its row).

**Where the details come from:**
- **Authors:** as listed in the search results. Google Scholar rows show at most three
  authors, so some author lists are incomplete.
- **Years:** from the search results. Where the results page had no year, the year was taken
  from the PDF.
- **Abstracts:** paraphrased from each PDF's abstract or, where there was none, from its
  introduction. Most search-result rows had no abstract.
- **Priority 3:** these papers are listed in a compact table without abstracts.

**Priorities follow the requested relevance order:**
1. cobot or collaborative-robotics curriculum design
2. industry needs assessment for courses
3. ABET SLO mapping methodology
4. robotics or automation lab course design

---

## Priority 1 — Must read

### Djuric2017 — Hands-on cobot curriculum
**Full title:** Hands-on Learning Environment and Educational Curriculum on Collaborative Robotics
**Authors:** A. Djuric, J. L. Rickli, V. M. Jovanovic, D. Foster
**Year:** 2017
**Abstract:** Describes teaching modules developed at Wayne State University to integrate collaborative robots into existing industrial automation curricula, in partnership with Oakland Community College. The goal is the first industry-relevant learning program on emerging cobot technology for advanced manufacturing. It serves students, industry professionals and academics.
**PDF link:** https://peer.asee.org/28428.pdf
**Priority:** 1
**Why:** It is the closest prior cobot curriculum and the baseline our paper differentiates from (CQ3).

### Ertekin2024 — Cobot-integrated robotic cell learning module
**Full title:** Interdisciplinary Senior Design Project to Develop a Teaching Tool: Cobot Integrated Robotic Cell Learning Module
**Authors:** Y. Ertekin, R. Y. Chiou, T. B. Tseng
**Year:** 2024
**Abstract:** Argues that cobots and automation methods are becoming essential alongside production industrial robots. It presents an interdisciplinary senior design project that built a Cobot Integration Learning Module for Drexel's Engineering Technology courses. The module ties together the robot, machine vision and production-cell components that were previously taught separately.
**PDF link:** https://peer.asee.org/47674.pdf
**Priority:** 1
**Why:** It is a work-cell integration lab module that matches our integration-demand finding (CQ1) and the Week 10 commissioning lab.

### Chiou2026 — Smart sorting cobot cell
**Full title:** Design of a Smart Sorting Cobot Cell as an Experiential Learning Tool in Robotics and Mechatronics
**Authors:** R. Y. Chiou, T. B. Tseng, Y. Ertekin
**Year:** 2026
**Abstract:** Presents the design, construction and programming of a smart cobot cell for robotics and mechatronics coursework. A senior design team built a pick-and-sort system that combines IFM 2-D and 3-D cameras with a UFactory Lite 6 arm. Students get hands-on experience with vision-guided robotic control.
**PDF link:** https://peer.asee.org/59371.pdf
**Priority:** 1
**Why:** It is a recent vision-guided cobot lab design, directly relevant to our vision lab (CQ4).

### Williams2023 — Industrial cobot lab
**Full title:** Development of a Cobot Lab to Support Next-Generation Applied Engineering Technology (PDF title: "Development of an Industrial Cobot Lab to Support Next-Generation Applied Engineering Technologists")
**Authors:** J. Williams
**Year:** 2023
**Abstract:** Frames cobots as a core Industry 4.0 technology for flexible, customized production. Describes redeveloping a manufacturing lab by replacing half of its ABB industrial robots with ABB GoFa cobots, informed by trade-show visits and industry advisors.
**PDF link:** https://peer.asee.org/43106.pdf
**Priority:** 1
**Why:** It compares a cobot lab with an industrial-robot lab and shows advisor-informed lab design (CQ3, CQ4).

### Jaksic2025 — Vertically integrated myCobot labs
**Full title:** Vertical Lab Integration with myCobot Robotic Arms
**Authors:** N. I. Jaksic
**Year:** 2025
**Abstract:** Describes five vertically integrated robotic lab modules built on small myCobot cobots. They span BS and MS mechatronics courses, from first-year Intro to Engineering through Industrial Robotics Lab, Intelligent Robotics and AI. The robotic tasks grow more advanced from course to course, so students' programming skills build up across the programs.
**PDF link:** https://peer.asee.org/57326.pdf
**Priority:** 1
**Why:** It is a cobot lab sequence placed across a curriculum, relevant to how our elective builds on the Industrial Robotics prerequisite (CQ4).

### Morse2023 — Robotics & automation curriculum to fill an industry gap
**Full title:** An interdisciplinary curriculum in robotics and automation to fill an industry gap
**Authors:** J. L. Morse, T. Bower, E. Plett
**Year:** 2023 (the search results said 2024; the PDF's copyright line says 2023)
**Abstract:** Employers report a shortage of graduates trained in PLC-based automation integrated with industrial robotics. Kansas State Salina noted that PLC automation had become the top-paying job for its engineering-technology graduates. In response, it built an interdisciplinary robotics and automation curriculum across its programs.
**PDF link:** https://peer.asee.org/46363.pdf
**Priority:** 1
**Why:** It is a direct "industry gap → robotics/automation curriculum" case, parallel to our CQ1 → course logic.

### Zilouchian2025 — Applied engineering curriculum aligned with industry demands
**Full title:** Transforming the Applied Engineering Curriculum: Bridging Student Potential and Industry Demands
**Authors:** A. Zilouchian, R. Y. Cash
**Year:** 2025
**Abstract:** Presents a proposed revision of Keiser University's Applied Engineering program, including a new certification program. The goal is to align the program with industry needs and academic standards while improving enrollment. It argues that private, mid-size universities can work closely with industry on timely curriculum changes.
**PDF link:** https://peer.asee.org/57716.pdf
**Priority:** 1
**Why:** It is a recent example of industry-needs-driven curriculum revision (CQ1, CQ5).

### Tahmina2023 — ABET assessment for a new employer-driven BSET
**Full title:** Implementing an Effective ABET Assessment Program for a New Bachelor of Science in Engineering Technology Degree
**Authors:** Q. Tahmina, K. Kelley, S. L. Furterer
**Year:** 2023
**Abstract:** The second paper on building an accreditation assessment process for Ohio State's new BSET program, launched in 2020. The program is employer-driven, with a curriculum based on industry needs for high-demand manufacturing occupations. The paper describes how ABET outcome assessment was set up for it.
**PDF link:** https://peer.asee.org/43538.pdf
**Priority:** 1
**Why:** It connects industry-needs-based curriculum design to ABET outcome assessment, which is our CQ1 → CQ2 pipeline.

### Haghighi2000 — ABET-compliant course profile & assessment model
**Full title:** Development and Implementation of an ABET Compliant Course Profile & Assessment Model
**Authors:** K. Haghighi, H. Diefes
**Year:** 2000
**Abstract:** Presents Purdue Agricultural & Biological Engineering's three-step model. First, faculty adopt program outcomes and performance criteria. Second, each instructor reduces their syllabus to course learning objectives and topics and rates how strongly the course addresses each outcome. The resulting profile reveals gaps between expected program outcomes and actual course-level outcomes.
**PDF link:** https://peer.asee.org/8289.pdf
**Priority:** 1
**Why:** It is an explicit course-to-ABET-outcome mapping method, directly comparable to our SLO mapping (CQ2). Don't confuse it with the 2025 Haghighi cobot-safety review.

### Carpenter2005 — Learning objectives for course design
**Full title:** Using Learning Objectives for Course Design and Curriculum Improvement
**Authors:** D. Carpenter
**Year:** 2005
**Abstract:** Defines learning objectives as observable, measurable statements of what students can do after a lecture, course or curriculum. Shows how they drive course design: identifying critical material, planning activities and writing exams. Also shows how they drive curriculum improvement.
**PDF link:** https://peer.asee.org/15458.pdf
**Priority:** 1
**Why:** It is the methodological basis for writing our SLO-linked competency statements (CQ2).

### Gurocak2008 — Direct measures for course outcomes
**Full title:** Direct Measures for Course Outcomes Assessment for ABET Accreditation
**Authors:** H. Gurocak
**Year:** 2008
**Abstract:** Presents a direct-measure approach in which each course outcome is mapped to specific homework and exam problems. The instructor tracks each student's performance on each outcome during the semester. Each student receives a 1–5 score per outcome alongside the letter grade.
**PDF link:** https://peer.asee.org/3493.pdf
**Priority:** 1
**Why:** It is a concrete mechanism for "verify an assessment exists for each SLO" (our mapping step 5).

### Lewin2023 — Unified MRE curriculum & course design workshops
**Full title:** Workshop on Unified Curriculum and Course Design for Mechatronics and Robotics Engineering
**Authors:** G. Lewin, R. Li, C. Berry, et al.
**Year:** 2023
**Abstract:** Mechatronics and robotics engineering (MRE) is emerging as a discipline but lacks standard course structures, curricula, platforms and materials. A multi-institution team has run workshops since 2018 to support MRE curriculum development and build an instructor community. The paper reports on those workshops and their course-design resources.
**PDF link:** https://peer.asee.org/44435.pdf
**Priority:** 1
**Why:** It is the community reference for robotics course design and relevant to CQ3 and CQ5.

### Williamson2007 — Course-level assessment for ABET
**Full title:** Course Level Assessment and Improvement: Applying Educational Pedagogy to ABET Accreditation
**Authors:** K. Williamson, M. Koretsky
**Year:** 2007
**Abstract:** Notes that most ABET EC2000 assessment work happens in individual courses through direct measures tied to program outcomes. Describes an approach grounded in educational pedagogy for designing course-level assessment and improvement.
**PDF link:** https://peer.asee.org/2188.pdf
**Priority:** 1
**Why:** It gives a course-level ABET assessment design for a single elective like ours (CQ2).

### Gintz2005 — Manufacturing automation education to close a competency gap
**Full title:** Manufacturing automation education for mechanical and manufacturing engineering technology students
**Authors:** J. Gintz, S. Danielson
**Year:** 2005
**Abstract:** The Society of Manufacturing Engineers identified manufacturing automation as a critical competency gap. Arizona State's MET and manufacturing ET programs responded with a six-course automation concentration. The paper describes the courses and how they target that gap.
**PDF link:** https://peer.asee.org/15202.pdf
**Priority:** 1
**Why:** It is an industry-identified competency gap turned into automation courses, a direct methodological analog (CQ1).

---

## Priority 2 — Should read

### Witherell2023 — Ethics of cobot implementation
**Full title:** Ethical Implications of COBOT Implementation
**Authors:** C. Witherell
**Year:** 2023
**Abstract:** Examines new ethical issues in Industry 4.0 manufacturing that come from wider cobot use. Identifies risks of physical harm, cyber-attack and electromagnetic-interference malfunctions, along with mitigation methods. Analyzes those risks against the NSPE Code of Ethics.
**PDF link:** https://peer.asee.org/43407.pdf
**Priority:** 2
**Why:** It is ready-made content for the SLO 4 (ethics/impact) component of our safety lecture.

### Latif2024 — Hands-on intro robotics course design
**Full title:** Intro to Robotics: Design and Development of a Hands-on Undergraduate Course on Robotics
**Authors:** T. Latif
**Year:** 2024
**Abstract:** Details how a hands-on undergraduate robotics course was developed by planning learning and lab modules for both beginners and advanced students. Covers kinematics, mobile robots and robotic-arm manipulation.
**PDF link:** https://peer.asee.org/45770.pdf
**Priority:** 2
**Why:** It is a recent lecture-plus-lab module planning example for a robotics course (CQ4).

### Eddy2000 — Course-level assessment model for ABET 2000
**Full title:** Setup of a Course Level Assessment for ABET 2000
**Authors:** P. Eddy, D. Pape
**Year:** 2000
**Abstract:** Observes that most ABET 2000 assessment literature addresses the program level, not the course level. Proposes a course-level model using formative course grading that tightly aligns course objectives with the tasks students perform.
**PDF link:** https://peer.asee.org/8695.pdf
**Priority:** 2
**Why:** It is an objective-to-task alignment model for course-level SLO evidence (CQ2).

### Cox1998 — Managing curriculum for ABET 2000
**Full title:** Managing Engineering Curriculum for ABET 2000
**Authors:** J. Cox, A. Parkinson
**Year:** 1998
**Abstract:** Describes BYU Mechanical Engineering's attempts to capture and manage the whole curriculum, so that every desired attribute is shown to be addressed somewhere. Discusses the strengths and weaknesses of the methods tried.
**PDF link:** https://peer.asee.org/7270.pdf
**Priority:** 2
**Why:** It is early curriculum-to-outcome mapping practice and background for CQ2.

### King2001 — ABET Criterion 3 through a laboratory course
**Full title:** Meeting ABET EC 2000 Criterion 3 Outcomes with a Laboratory Course
**Authors:** R. King, J. Gosink
**Year:** 2001
**Abstract:** Describes the Colorado School of Mines Engineering Division's sequence of multidisciplinary laboratory courses and how it is used to meet ABET Criterion 3 student outcomes. (Summarized from the introduction; the PDF has no abstract section.)
**PDF link:** https://peer.asee.org/9546.pdf
**Priority:** 2
**Why:** It shows lab courses carrying ABET outcome evidence, which is how our 10 labs evidence SLOs 1, 6 and 7.

### Yilmaz2012 — Two-semester project-based robotics curriculum
**Full title:** A Two-semester Project-based Robotics Curriculum
**Authors:** M. Yilmaz, S. Ozcelik, N. Yilmazer
**Year:** 2012
**Abstract:** Not in the search results and not extracted (the PDF's first page is author biographies). The title and the authors' Texas A&M–Kingsville EECS affiliation indicate a two-semester robotics course sequence built around projects.
**PDF link:** https://peer.asee.org/20877.pdf
**Priority:** 2
**Why:** It is a robotics lecture/project sequencing example (CQ4).

### Michalson2009 — WPI Unified Robotics III & IV
**Full title:** Balancing Breadth and Depth in Engineering Education: Unified Robotics III and IV
**Authors:** W. Michalson, G. Fischer, T. Padir
**Year:** 2009
**Abstract:** WPI's Robotics Engineering program combines EE, ME and CS in unified robotics courses. Packing in that much multidisciplinary material forces trade-offs between foundation and application. The paper describes how Unified Robotics III and IV balance breadth and depth.
**PDF link:** https://peer.asee.org/5481.pdf
**Priority:** 2
**Why:** It addresses the breadth-versus-depth trade-off directly relevant to fitting cobot topics into 10 weeks (CQ4).

### Gennert2020 — Building the MRE education community
**Full title:** Workshops for Building the Mechatronics and Robotics Engineering Education Community
**Authors:** M. Gennert, N. Lotfi, J. Mynderse, et al.
**Year:** 2020
**Abstract:** Argues that intelligent autonomous systems, including Industry 4.0 manufacturing, need interdisciplinary mechanical, electrical, computer and systems skills. Presents mechatronics and robotics engineering (MRE) as the discipline that can supply them. Reports on workshops to build an MRE educator community.
**PDF link:** https://peer.asee.org/35710.pdf
**Priority:** 2
**Why:** It is the precursor to Lewin2023 and gives CQ3 context on MRE curriculum norms.

### Li2024 — AI-enhanced module in a robotics course
**Full title:** Designing an AI-Enhanced Module for Robotics Education in Mechanical Engineering Technology
**Authors:** W. Li, Y. Hung, R. Guttman
**Year:** 2024
**Abstract:** Designs a five-week AI/ML module inside an existing SUNY Farmingdale MET robotics course. It is aimed at students with limited math and programming background. It emphasizes accessible tools, such as computer vision and NLP, applied to robotics and automation rather than deep theory.
**PDF link:** https://peer.asee.org/49433.pdf
**Priority:** 2
**Why:** It is a model for scoping our AI and learning-from-demonstration elective segments within limited weeks.

### Oruc2026 — AI, probability & robotics for ME students
**Full title:** An Integrated Approach to AI, Probability and Robotics Education for Mechanical Engineering Students
**Authors:** O. Oruc
**Year:** 2026
**Abstract:** Not in the search results. The introduction argues that AI is turning robots from repetitive process machines into adaptive decision-making systems, and that ME education must respond with integrated AI, probability and robotics content.
**PDF link:** https://peer.asee.org/57950.pdf
**Priority:** 2
**Why:** It is current context for where robotics electives are heading (trends, CQ3).

### Gharib2025 — Testbench for teaching Python and robotics
**Full title:** Novel Testbench and Controller for Teaching Python and Robotics in Mechatronics Engineering
**Authors:** M. Gharib, J. Jalomo, G. Tijerina
**Year:** 2025
**Abstract:** Argues that the gap between learning to code and running code on real hardware lowers student interest in programming. Presents a testbench and controller that integrate experimental sessions, so Python code drives robotic hardware.
**PDF link:** https://peer.asee.org/57004.pdf
**Priority:** 2
**Why:** It is relevant to our Python/RTDE lab components on the UR5e.

### Fidan2023 — Assessing ABET SOs in a manufacturing lab course
**Full title:** Assessment of the ABET Student Outcomes in a Service Learning based Subtractive Manufacturing Course
**Authors:** I. Fidan
**Year:** 2023
**Abstract:** Describes service-learning enhancements to a lab-heavy engineering-technology CNC machining course. Student teams design, simulate and machine a functional product, and ABET student outcomes are assessed from the project.
**PDF link:** https://peer.asee.org/42332.pdf
**Priority:** 2
**Why:** It is an example of assessing ABET SOs through a hands-on manufacturing lab project.

### Garry2011 — Rubrics for ABET student outcomes
**Full title:** Examples of Rubrics Used to Assess ABET Student Outcomes in a Capstone Course
**Authors:** B. Garry
**Year:** 2011
**Abstract:** South Dakota State's EET program defined sixteen student outcomes with its alumni and industrial advisory board: ABET (a)–(k) plus program and university outcomes. The paper gives the rubrics used to assess them in the capstone course.
**PDF link:** https://peer.asee.org/36502.pdf
**Priority:** 2
**Why:** It provides reusable rubric templates for our SLO assessments.

### Murray2009 — Marker problems for ABET course assessment
**Full title:** Improving an ABET Course Assessment Process That Involves Marker Problems and Projects
**Authors:** B. Murray, R. McGrann
**Year:** 2009
**Abstract:** Describes an eight-year system in Binghamton Mechanical Engineering that uses "marker" problems and projects to track student performance on outcomes. The tracking supports ABET continuous improvement.
**PDF link:** https://peer.asee.org/5058.pdf
**Priority:** 2
**Why:** It is an alternative direct-measure scheme to Gurocak2008 for SLO evidence.

### Skvarenina2008 — Assessing ABET "soft skills" in technical courses
**Full title:** Incorporating and Assessing ABET "Soft Skills" in the Technical Curriculum
**Authors:** T. Skvarenina
**Year:** 2008
**Abstract:** ABET requires assessment of soft-skill outcomes such as ethics and diversity, which are usually taught in humanities courses where direct evidence is hard to collect. Argues for building and assessing these skills inside technical courses instead.
**PDF link:** https://peer.asee.org/4089.pdf
**Priority:** 2
**Why:** It is relevant to closing our SLO 3/4/5 (communication, ethics, teamwork) gaps within a technical elective.

### Agheli2024 — RBE-tailored first-year programming course
**Full title:** WIP: The Necessity of an RBE-Tailored First-Year Programming Course in the Robotics Engineering Curriculum
**Authors:** M. Agheli, G. Lewin, M. Nemitz
**Year:** 2024
**Abstract:** WPI Robotics Engineering surveyed students and faculty and found a programming-proficiency gap in later courses. Surveys in advanced courses and a market review informed a new tailored first-year programming course.
**PDF link:** https://peer.asee.org/48320.pdf
**Priority:** 2
**Why:** It is a survey-based gap identification → course design example (CQ1-style method within academia).

### Fox2004 — Robotics in a senior capstone
**Full title:** Featuring Robotics in a Senior Design Capstone Course
**Authors:** H. Fox
**Year:** 2004
**Abstract:** Describes an EET senior capstone where students design, build, test and document an autonomous mobile robot that integrates mechanical, electrical and microcontroller systems. It follows TAC/ABET guidance on open-ended design problems.
**PDF link:** https://peer.asee.org/13961.pdf
**Priority:** 2
**Why:** It is an ABET-framed robotics project course and background for our final project design.

### Yu2001 — Multidisciplinary model for robotics in engineering education
**Full title:** A Multidisciplinary Model for Using Robotics in Engineering Education
**Authors:** X. Yu, W. White, S. Smith
**Year:** 2001
**Abstract:** Inexpensive robot kits make hands-on robotics feasible across EE, ME, IE and CS. Students' unfamiliarity with the other disciplines is the main obstacle. Proposes a model for multidisciplinary cooperation to overcome it.
**PDF link:** https://peer.asee.org/9577.pdf
**Priority:** 2
**Why:** It is background on multidisciplinary robotics teams, relevant to SLO 5 (teamwork).

---

## Priority 3 — Optional (compact list)
These are broadly about curriculum, ABET assessment or pre-college robotics, and mostly from
other disciplines. Abstracts were not extracted. All IDs are confirmed except where flagged.

| Key | Full title | Authors | Year | PDF link |
|---|---|---|---|---|
| Dalal2026 | EWFD: Building Teacher Capacity to Advance Pre-college Engineering and Robotics Education | Dalal M., Carberry A. | 2026 | https://peer.asee.org/59619.pdf |
| Wu2026 | Integrating Robotics and Engineering Education: Initial Validation Testing of an SCCT- and CT-Based Survey Instrument (WIP) | Wu J., Carberry A. | 2026 | https://peer.asee.org/60118.pdf |
| Fabe2026 | Is Access Enough? Examining the Impact of Additive Manufacturing Access on Student Design Self-Efficacy in ABET-Compliant Mechanical Engineering Curriculum | Fabe P. | 2026 | https://peer.asee.org/60246.pdf |
| Philipp2025 | Integrating Engineering Design and Robotics in Pre-College Education: A Hands-On Approach with Lego Robotics (Resource Exchange) | Philipp N., Winzer R. | 2025 | https://peer.asee.org/56830.pdf |
| Doan2025 | FRCDesign.org - An Open source Advanced CAD and Engineering Design Course for Highschool Robotics (Curriculum Exchange) | Doan D., Mi J. | 2025 | https://peer.asee.org/56599.pdf |
| Guilford2025 | Impact of a curriculum and design course redesign on student’s engineering design process knowledge | Guilford W. | 2025 | https://peer.asee.org/56735.pdf |
| Salinas2024 | Sociotechnical Integration as Programmatic Foundation in Engineering: Curriculum Design and ABET Assessment Protocols | Salinas C., Nieusma D. | 2024 | https://peer.asee.org/47984.pdf |
| Swenty2024 | A Comparison of Civil Engineering Curriculum and EAC-ABET Civil Engineering Program Criteria | Swenty M., Swenty B. | 2024 | https://peer.asee.org/46429.pdf |
| Pagano2024 | Starting from Scratch: Designing an Engineering Ethics Course to Help Meet ABET Outcomes and the University of Washington's "W" (Writing) Course Designation | Pagano M., Arnold L., Dillon H. | 2024 | https://peer.asee.org/49054.pdf |
| Aveta2023 | Preliminary assessment of “ECE Engineering Laboratory” course for a redesigned first-year engineering curriculum | Aveta F., McCusker J. | 2023 | https://peer.asee.org/43942.pdf |
| Díaz2023 | Improving Graduate Engineering Education through Communities of Practice Approach: Analysis of Implementation in Computer Science, Robotics, and Construction Engineering Courses | Díaz B., Lynch C., Han K. | 2023 | https://peer.asee.org/43581.pdf |
| Shen2023 | Robotics-empowered convergence engineering education | Shen H., Petrossian A., Vizcarra J. | 2023 | https://peer.asee.org/44155.pdf |
| Rea2021 | The hidden curriculum and the professional formation of responsible engineers: A review of relevant literature in ASEE conference proceedings | SC Rea, K Shiekh, Q Zhu | 2021 | https://peer.asee.org/37866.pdf |
| Sawatzki2021 | Work in Progress: Using Cost-effective Educational Robotics Kits in Engineering Education | Sawatzki C., Muraleedharan R. | 2021 | https://peer.asee.org/38209.pdf |
| Goodman2021 | Design Across the Curriculum: Reinforcing the Design Process in a Chemistry-for-Engineers Course | Goodman K., Stirrup S. | 2021 | https://peer.asee.org/36902.pdf |
| Skenes2020 | Teaching Engineering in the General Education Curriculum | Skenes K., Rabb R., Washuta N. | 2020 | https://peer.asee.org/35779.pdf |
| Pannier2020 | Diversity and Inclusion in Mechatronics and Robotics Engineering Education | Pannier C., Berry C., Morris M. | 2020 | https://peer.asee.org/34471.pdf |
| Chandramouli2019 | Integrating Active/Collaborative Learning in Computer-Centered Course Curriculum | Chandramouli M., Hixon E. | 2019 | https://peer.asee.org/32982.pdf |
| Qi2018 | Work in Progress: Sustainable Engineering Education in the Mechanical Engineering Curriculum | Qi H. | 2018 | https://peer.asee.org/31307.pdf |
| Dibiasio2018 | Many Hands on the Elephant: How a Transdisciplinary Team Assesses an Integrative Course | D. Dibiasio, K. Boudreau, Leslie L. Dodson | 2018 | https://peer.asee.org/30787.pdf |
| Watson2017 | A systematic review of sustainability assessments in ASEE proceedings | MK Watson, E Barrella | 2017 | https://peer.asee.org/27525.pdf |
| Mendoza2017 | Geographically Distributed Teams in Engineering Design: Best Practices and Issues in Cases of International Teams Working from Different Continents | C. Mendoza, D. Martínez, Maurice Forget | 2017 | https://peer.asee.org/28403.pdf |
| Danowitz2017 | Group Work Versus Informal Collaborations: Student Perspectives | Andrew Danowitz | 2017 | https://peer.asee.org/29218.pdf |
| White2017 | Using Student Generated Senior Design Project Ideas to Achieve ABET Student Outcomes in a Chemical Engineering Process Design and Economics Course | White J., Palazoglu A. | 2017 | https://peer.asee.org/29089.pdf |
| Dudeck2017 | Assessing ABET Outcome E in a Junior Level Circuit Analysis Course Using a TPN Design Problem. | Dudeck K. | 2017 | https://peer.asee.org/29249.pdf |
| Yilmaz2016 | Aerospace Living Learning Community (Aerospace LLC) for First-Year Students | Nadir Yilmaz, Isabella A. Rodriguez, David Yoon | 2016 | https://peer.asee.org/38978.pdf |
| Zubarriain2015 | Developing Courseware for Robotics in Pre-engineering Education for High School Students | Zubarriain J., Kumia N., He S. | 2015 | https://peer.asee.org/23837.pdf |
| Shankar2015 | Precision Low-cost Robotics for Math Education (Work In Progress) | Ravi Shankar, Jean Lapaix, C. Weinthal | 2015 | https://peer.asee.org/24579.pdf |
| Blandford2015 | A Junior-level EE Projects Course with ABET Rubrics | Blandford D., Randall M. | 2015 | https://peer.asee.org/23400.pdf |
| Neeley2014 | Study Abroad as a Means to Achieving ABET Criterion 3 Outcomes: A Case Study in Course Design and Assessment | Neeley K. | 2014 | https://peer.asee.org/23069.pdf |
| Robinson2014 | Robotics and Engineering Course Curriculum (Curriculum Exchange) | Robinson N., Rosen J., Koval J. | 2014 | https://peer.asee.org/22992.pdf |
| Stone2013 | An Evolving Capstone Course used in ABET Assessment | Stone W., Chang G. | 2013 | https://peer.asee.org/19178.pdf |
| Lück2012 | Progress with a Synergistic Mechanical Engineering Degree Program | C. Lück | 2012 | https://peer.asee.org/53246.pdf |
| Alemdar2011 | Introducing K-12 Teachers to LEGO Mindstorm Robotics Through a Collaborative Online Professional Development Course | Alemdar M., Rosen J. | 2011 | https://peer.asee.org/18169.pdf |
| Schneider2011 | Developing an Application to Manage and View ABET Course Material | Schneider S. | 2011 | https://peer.asee.org/17734.pdf |
| Simmons2010 | Prioritizing Teamwork: Promoting Process And Product Effectiveness In The Freshman Engineering Design Course | Kyle Simmons, Susannah J. Sample, A. Kedrowicz | 2010 | https://peer.asee.org/16172.pdf |
| Adams2010 | Renewable Energy Education at Merrimack College | John Adams | 2010 | https://peer.asee.org/53838.pdf |
| Chiou2010 | Experience In Implementation Of Nsf Web Based Technology Projects In Curriculum, Course, And Laboratory Development For First Time New Abet Accreditation | Chiou R., Danley W. | 2010 | https://peer.asee.org/16826.pdf |
| Joye2010 | A LIFELONG LEARNING EXERCISE (ABET REQUIRED) IN AN UNDERGRADUATE FLUIDS COURSE | Joye D. | 2010 | https://peer.asee.org/50091.pdf |
| Klein-Gardner2009 | Bioprocess Engineering Curriculum Development And Assessment | Klein-Gardner S., Williams R., Sullivan S. | 2009 | https://peer.asee.org/4756.pdf |
| Bardet2008 | Performance Assessment For Civil Engineering Curriculum | Bardet J., Ragusa G., Meyer F. | 2008 | https://peer.asee.org/3775.pdf |
| Heywood2008 | Philosophy, Engineering Education And The Curriculum. | Heywood J. | 2008 | https://peer.asee.org/3590.pdf |
| Narayanan2007 | Assessment Of Ethics Modules In An Engineering Curriculum | Narayanan M. | 2007 | https://peer.asee.org/1472.pdf |
| Bucks2007 | AC 2007-1936: FACILITATING MULTIDISCIPLINARY TEAMS IN A SERVICE-LEARNING ENVIRONMENT | G. Bucks, W. Oakes, C. Zoltowski | 2007 | https://peer.asee.org/2551.pdf |
| Wells2007 | AC 2007-100: ON THE STRUCTURE AND CHARACTER OF GRADUATE EDUCATION IN MANUFACTURING | D. Wells, R. Bennett, Casey W. Radtke | 2007 | https://peer.asee.org/1515.pdf |
| Barr2006 | Current Status of Engineering Education and ASEE | RE Barr | 2006 | https://peer.asee.org/38829.pdf |
| Geiger2006 | A New Model For Undergraduate Engineering Education? The Engineering Management Curriculum At The University Of Arizona: A Template For Undergraduate Engineering Education | Geiger G. | 2006 | https://peer.asee.org/393.pdf |
| Daniel2006 | ABET Outcome Assessment and Improvement through the Capstone Design Course in an Industrial Engineering Curriculum | S. Daniel, Devna F. Popejoy-Sheriff, J. Min | 2006 | https://peer.asee.org/1082.pdf |
| Liang2006 | Redevelopment Of A Design Course Fills A Gap In The Curriculum | Liang Z. | 2006 | https://peer.asee.org/1456.pdf |
| Bland2005 | Can ABET Professional Skills Stimulate Curriculum Changes That Aid in Student Recruitment? | Bland L. | 2005 | https://peer.asee.org/51923.pdf |
| Johnson2004 | Curriculum, Pedagogy, And Assessment In Engineering Education Reform (⚠ ID opens "Constituent Influences on Engineering Curricula", same authors, 2004 — check) | Johnson G., Siller T. | 2004 | https://peer.asee.org/13162.pdf |
| Josephson2004 | A Self Assessment Of Computer Science Education In A Chemical Engineering Curriculum | Josephson W., Vahdat N., Kwon K. | 2004 | https://peer.asee.org/14100.pdf |
| Murphy2004 | Building Safety Education Into The Engineering Curriculum | Murphy D. | 2004 | https://peer.asee.org/12717.pdf |
| Stetler2004 | Portfolio Assessment And Improvement For A First Year Engineering Curriculum | Stetler L., Kellogg S. | 2004 | https://peer.asee.org/13583.pdf |
| Dettman2004 | Development And Assessment Of A New Project/Practice Based Civil Engineering Curriculum | Dettman M. | 2004 | https://peer.asee.org/13320.pdf |
| Pandian2004 | Playful Learning: Robotics and Mechatronics Projects for Innovative Engineering Education | Pandian S. | 2004 | https://peer.asee.org/39988.pdf |
| Shaban2004 | Integrated Circuits Design Course to Satisfy ABET Design Requirements in Electrical Engineering | Shaban E. | 2004 | https://peer.asee.org/39980.pdf |
| Trussell2004 | Abet 2000 And Ethics: Partnering With Librarians To Embed Ethics Into Course Curricula | Trussell A. | 2004 | https://peer.asee.org/13174.pdf |
| Gassert2003 | A Four Year Biomedical Engineering Design Curriculum Assessment And Improvement | Gassert J. | 2003 | https://peer.asee.org/11995.pdf |
| Leonard2003 | Department Level Reform Of Undergraduate Industrial Engineering Education: A New Paradigm For Engineering Curriculum Renewal | M. Leonard | 2003 | https://peer.asee.org/12312.pdf |
| Cameron2003 | Multidisciplinary Dynamic Systems Curriculum | T. Cameron, R. Hobson, G. Huvard | 2003 | https://peer.asee.org/11622.pdf |
| Kim2003 | Impact Of Abet Ec 2002 On A Chemical Engineering Curriculum | Kim N., Clancey S. | 2003 | https://peer.asee.org/11715.pdf |
| Yoo2003 | Web Based Course Exit Survey For Abet Ec2000 | Yoo W., Mak F., Frezza S. | 2003 | https://peer.asee.org/12639.pdf |
| Murphy2003 | Accreditation Preparations Of A Collaborative Mechanical Engineering Program Under Abet Ec 2000 | Murphy W., Lineberry G. | 2003 | https://peer.asee.org/11734.pdf |
| Nasr2002 | Achieving Those Difficult Abet Program Educational Outcomes Through A Capstone Design Course | Nasr K., Berg R. | 2002 | https://peer.asee.org/11144.pdf |
| Frey2002 | Ethics Across The Curriculum: An Effective Response To Abet 2000 | Frey W., Sánchez H., Cruz-Cruz J. | 2002 | https://peer.asee.org/10558.pdf |
| Chassapis2001 | Implementation Of Assessment Procedures Into The Mechanical Engineering Curriculum | Chassapis C., Pochiraju K., Esche S. | 2001 | https://peer.asee.org/9351.pdf |
| McLauchlan2001 | An Assessment And Evaluation Of An Integrated Engineering Curriculum | McLauchlan R., Crosby J., Weckman G. | 2001 | https://peer.asee.org/8926.pdf |
| Marshall2001 | Integrating Ethics Education Into The Engineering Curriculum | Marshall J., Marshall J. | 2001 | https://peer.asee.org/11776.pdf |
| Ravikumar2001 | Assessing And Improving A Senior Design Project Course For Undergraduates In Mechanical Engineering Based On New Abet Guidelines | Ravikumar P. | 2001 | https://peer.asee.org/8919.pdf |
| Kelly2001 | Modernization Of An Aircraft Maintenance Curriculum: Measuring Up To The Tac Of Abet | Kelly T., Cowin A. | 2001 | https://peer.asee.org/9567.pdf |
| Tooley1999 | Using A Capstone Design Course To Ensure Abet 2000 Program Outcomes | Tooley M., Hall K. | 1999 | https://peer.asee.org/8024.pdf |
| Avanzato1998 | Collaborative Mobile Robot Design In An Introductory Programming Course For Engineers | Avanzato R. | 1998 | https://peer.asee.org/6966.pdf |
| Cherno1998 | Starting An Integrated Humanities/Social Science Program For An Engineering Curriculum: Curriculum And Course Design | Cherno M. | 1998 | https://peer.asee.org/7422.pdf |
| Tuttle1996 | Teaching Design For Manufacturability: The Historical Events, The Current Events And The Future Events | B. Tuttle | 1996 | https://peer.asee.org/6315.pdf |
| Sbenaty-nd | Innovations In Curriculum Integration, Delivery, And Assessment For Engineering And Technology Education | Sbenaty S. | n.d. | https://peer.asee.org/8458.pdf |
| Fisher-nd | Sustainability and Life Cycle Assessment in Engineering Curriculum | Fisher M., Budnik E., Harmon B. | n.d. | https://peer.asee.org/44847.pdf |
| Needel-nd | Robotics as a Vehicle for Engineering Education | Needel G. | n.d. | https://peer.asee.org/52787.pdf |

---

## No confirmed numeric ID (4)
| Title | Authors | Year | Link found | Status |
|---|---|---|---|---|
| Looking Ahead: Implementing a Robotics Research Lab at a Community College to Support Undergraduate Research | Siggelkoe E., Walsh C., Golecki H. | 2025 | https://doi.org/10.18260/3-1-1153-36066 | The DOI ends in 36066, but `peer.asee.org/36066.pdf` opens a different paper ("Adventures in Collaborative Grassroots Undergraduate STEM Inclusion Work"). Open the DOI in a browser to find the right PDF. **Would be Priority 2** (robotics lab design). |
| Risk-Based Process Safety in Chemical Engineering Curriculum | Forest J. | 2018 | https://doi.org/10.18260/2-1-370.660-106895 | Not on PEER (the ID returns 404). Low relevance. |
| ASEE Today | S. Sorby, R. C. C. Guerra, M. Lord | 2020 | https://www.jstor.org/stable/48651100 | A JSTOR magazine item, not a PEER paper. Skip. |
| 2020 ASEE Annual Conference+ June 21–24 | P. Home-Douglas | 2020 | https://www.jstor.org/stable/26920056 | A JSTOR conference notice, not a paper. Skip. |

---

## Carried over from the previous version of this list (commit 1bbcc99)
These Priority 1 papers came from `curriculum-design-methods-search.md` and are **not** in
the three result pages above. Keep downloading them. Full entries are in commit `1bbcc99`.

| Key | PDF link |
|---|---|
| Stanton2015 (industry needs assessment → objectives) | https://peer.asee.org/academic-needs-assessment-to-inform-course-and-program-design-a-hybrid-vehicle-engineering-program-as-a-case-study.pdf |
| Hochstein2000 (DACUM) | https://peer.asee.org/8257.pdf |
| Ciocci2003 (DACUM tasks → outcomes) | https://peer.asee.org/11482.pdf |
| Lima2026 (industry survey → student outcomes) | https://peer.asee.org/58808.pdf |
| Mohammed2022 (backward design) | https://peer.asee.org/41806.pdf |
| Ajaykumar2023 (UR5 kinesthetic programming curricula, PLOS ONE) | https://journals.plos.org/plosone/article/file?id=10.1371/journal.pone.0294786&type=printable |
| Esposito2025b (ABET robotics criteria, IEEE RAM; may need WWU Library) | https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11157807 |

The previous version also listed open-access Factor B/C papers: Matheson2019, Haghighi2025,
Abu-Dakka2020, PerezUbeda2020 and Barekatain2024. See commit `1bbcc99` for their links.
