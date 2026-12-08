---
project: cobot-curriculum
type: data
date: 2026-12-08
tags: [cobot-curriculum, cobot-applications, factor-b, literature, course-content]
---
# Cobot Industrial Applications Survey (Factor B)

Purpose: document what cobots actually do in real deployments (2010–2026): tasks, control
strategies, human-robot interaction (HRI) patterns and integration requirements. The results
feed refinement of the 10-week lecture/lab sequence.

## Search summary
- **Date:** 2026-12-08
- **Queries (16):** 7 specified web queries (applications survey; use cases in assembly; UR5/UR10
  applications; HRC case studies; force control; machine tending/assembly/welding; ISO/TS 15066
  deployment). 2 site-restricted academic queries (IEEE Xplore, ASEE PEER). 1 review query by
  sector. 6 gap-filling queries (food/palletizing, aerospace, electronics/PCB, lab/pharma,
  vision inspection, hand guiding/impedance assembly).
- **Verification levels used below:**
  - ✔ = scholarly or agency source read directly (publisher page, PMC, arXiv, EU-OSHA PDF)
  - ◐ = vendor or trade-press case study read directly; outcome figures are self-reported
  - ○ = seen only in search-result summaries, **not opened**; use as a lead only
- **Gaps:**
  - The site-restricted IEEE Xplore query returned only one Xplore record; the search engine
    does not index Xplore well.
  - Two Springer reviews were behind a login and could not be read (see Leads):
    J. Intell. Robot. Syst. 2024, DOI 10.1007/s10846-024-02141-z; J. Intell. Manuf.,
    DOI 10.1007/s10845-023-02137-w.
  - ASEE PEER hits were educational, not industrial (already covered in
    `literature/notes/curriculum-design-methods-search.md`).
  - Crossref rate-limited several lookups.

**HRI type vocabulary.** Sequential / simultaneous / supervisory, mapped to the four levels
defined by Matheson et al. (2019):
- *Coexistence:* same environment, no interaction
- *Synchronised:* same workspace, different times
- *Cooperation:* same workspace and time, separate tasks
- *Collaboration:* the same task, done together

## Baseline from reviews
- **Matheson2019** ✔. Matheson, Minto, Zampieri, Faccio, Rosati, "Human–Robot Collaboration in
  Manufacturing Applications: A Review," *Robotics* 8(4):100, 2019, doi:10.3390/robotics8040100.
  Reviews 41 experimental papers (2009–2018).
  - **Applications:** two main categories, *assembly* and *human assistance* (part handover,
    quality control, machine tending).
  - **Control approaches:** vision, position, impedance and admittance.
  - **Safety:** relies on the four ISO/TS 15066 modes: hand guiding, safety-rated monitored
    stop, speed and separation monitoring (SSM), and power and force limiting (PFL).
- **Taesi2023** ✔ (metadata). Taesi, Aggogeri, Pellegrini, "COBOT Applications—Recent Advances
  and Challenges," *Robotics* 12(3):79, 2023, doi:10.3390/robotics12030079. Covers industrial and
  service cobot applications (control, perception, ML). The search summary reported automotive
  and electronics as the most-involved sectors; that claim was not checked against the text.
- **Othman2023** ✔ (metadata). Othman & Yang, "Human–Robot Collaborations in Smart Manufacturing
  Environments: Review and Outlook," *Sensors* 23(12):5663, 2023, doi:10.3390/s23125663.
- **Haghighi2025** ✔. Haghighi et al., "A comprehensive review and bibliometric analysis on
  collaborative robotics for industry: safety emerging as a core focus," *Front. Robot. AI* 12,
  2025, doi:10.3389/frobt.2025.1605682. A scoping review of 532 papers (1996–2022). Its
  introduction cites the collaborative modes under **ISO 10218-2:2025** (see Implication 4).

---

## Metal & machining — CNC machine tending
**Control strategy:** Position control (taught waypoints). Digital I/O handshakes with the CNC
(door, chuck, cycle start).
**HRI type:** Supervisory / sequential (coexistence to synchronised). Operators refill trays and
change jobs; the cobot runs the machine without fencing after a risk assessment.
**Key technical requirements:** gripper and fixture design; pallet/tray user frames; payload
setting; I/O integration with machine controller; cycle-time balancing; safety configuration
for an unfenced cell.
**Course relevance:** Topics 6 (programming), 7 (payload & tooling), 10 (commissioning);
I/O handshaking within Topic 6.
**Reference:**
- ◐ FME Feinmechanik AG (Switzerland, medical-tech precision parts): a UR5 tends two facing
  machines and a UR10 positions the next part on the UR5's signal, with no safety housing.
  Universal Robots case story, https://universal-robots.com/case-stories/fme-feinmechanik-ag
- ◐ Raymath (Ohio): UR cobots in ProFeeder cells on two Hurco CNCs, reporting a >600%
  machining productivity gain. IFR case study, 4 Nov 2024,
  https://ifr.org/case-studies/industrial-robots/cobots-boost-production-200-on-welding-and-600-on-machine-tending
- Trade sources call machine tending the most common cobot application (◐/○).

---

## Metal fabrication — Arc welding (MIG/TIG)
**Control strategy:** Position/path control along taught weld paths, with weld-parameter control
by the welding power source.
**HRI type:** Sequential (synchronised). The operator loads and clamps the part, then the
cobot welds. At Raymath, one operator runs two cells.
**Key technical requirements:** precise torch TCP calibration; work-object frames on fixtures;
path teaching (touch-to-teach or app-based); positioners for reach; arc, fume and spatter
hazards. A torch-equipped cobot is not "inherently safe", so a task-level risk assessment is
required.
**Course relevance:** Topics 2 (frames & TCP), 6 (programming), 7 (tool configuration),
5 (risk assessment).
**Reference:**
- ◐ Healy, W., "The Evolution of Cobot Welding," *Welding Digest* (AWS), Sept 2024 (author is
  UR's welding segment manager). Covers GMAW, GTAW, plasma, laser and spot welding;
  touch-to-teach and model-based paths.
  https://www.aws.org/magazines-and-media/welding-digest/2024/september/wd-sept-24-the-evolution-of-cobot-welding
- ◐ Raymath (IFR 2024, above): four MIG cells plus TIG on aluminium/stainless. Reports twice
  the speed with half the operators; aluminium part weld time cut from 15 to 5–6 min.

---

## Food & beverage / consumer goods — End-of-line palletizing
**Control strategy:** Position control generated from pallet patterns; often a 7th-axis lift to
reach stack height.
**HRI type:** Supervisory (coexistence). Operators swap full pallets and replenish slip sheets
while the cell keeps running.
**Key technical requirements:** correct payload and centre-of-gravity settings near rated
payload; vacuum EOAT for multi-case picks; pallet user frame and pattern generation; reach and
cycle-time analysis; safety configuration for operator pallet-change zones.
**Course relevance:** Topics 7 (payload & EOAT), 6 (pattern programming), 8 (workspace layout
& reach), 10 (cycle time).
**Reference:**
- ◐ Gerke, G., "Cascade Coffee Ramps Cobot Palletizing Operations," *Food Engineering*,
  6 Feb 2024. Six UR10e cobots with Schmalz vacuum grippers (Robotiq/Olympus Controls) handle
  2,500–6,500 cases/day. Reports ROI of about 13 months on the trial unit and under 11 months
  on the full package. https://www.foodengineeringmag.com/articles/101852-cascade-coffee-ramps-cobot-palletizing-operations
- ○ Napco Brands (UR10e), Nutriset (UR20) and winery palletizing cases (Robotiq/UR, vendor):
  leads only.

---

## Automotive supplier — Ergonomic part lifting with hold-for-inspection
**Control strategy:** Position control along hard-coded paths, with **power and force
limiting**. The cobot had to be slowed below its maximum speed so that speed and force checks
stayed within the regulatory limits.
**HRI type:** Simultaneous (collaboration). The cobot lifts a 2.5–3.5 kg part and holds it while
the worker inspects it. On the worker's go-ahead it places the part on a pallet. It makes
600–700 lifts per day.
**Key technical requirements:**
- risk assessment and collision force/pressure testing before certification
- force limits that depend on the body region exposed (above waist vs. above shoulder), so
  operator height matters
- paths planned to keep sharp or heavy parts away from workers
- the speed-safety trade-off against production rate
- operator training
**Course relevance:** Topic 5 (HRC safety — PFL limits, body-region thresholds, risk
assessment). Topic 8 (workspace design). A ready-made case for SLO 4 discussion.
**Reference:** ✔ EU-OSHA, "Case study: Collaborative robot lifting parts in an automotive and
industrial supplier (ID1)," European Agency for Safety and Health at Work, 2023. Slovenian
factory; six-axis cobot with 15 kg payload.
https://healthy-workplaces.osha.europa.eu/sites/hwc/files/hwc/publication/Collaborative-robot-lifting-parts_en.pdf

---

## Automotive supplier — Automated sewing with in-line seam QC
**Control strategy:** Position/path control of a customised single-arm cobot, followed by an
automated seam-quality check.
**HRI type:** Sequential (synchronised). The worker supplies material and starts the cycle,
the cobot sews and runs an initial QC, and the worker does further assembly steps in
parallel.
**Key technical requirements:** path accuracy along a complex seam pattern; custom
end-effector; in-process inspection; deciding which variants stay manual (most sewing is still
too complex for the cobot).
**Course relevance:** Topics 6 (path programming), 7 (tooling), 9 (in-line inspection).
**Reference:** ✔ EU-OSHA, "Case study: Collaborative robot that automates sewing of bags in
automotive supplier industry (ID5)," 2023. Portuguese plant of a global drive/chassis supplier.
https://healthy-workplaces.osha.europa.eu/sites/hwc/files/hwc/publication/5Collaborative-robot-sewing_en.pdf

---

## General manufacturing — Assembly support with AGV material supply
**Control strategy:** Position control (non-AI cobots that lift and hold workpieces). Separate
sorting robots use vision-based part recognition. AGVs deliver material.
**HRI type:** Simultaneous (cooperation/collaboration). The cobot lifts and holds the workpiece
while the worker assembles or inspects it.
**Key technical requirements:** thorough risk assessment (forces, squeezing, bumping, electrical
hazards, magnetic fields affecting pacemakers); training; qualified-personnel rules;
integration with AGV logistics.
**Course relevance:** Topics 5 (risk assessment), 8 (cell layout & logistics), 10 (integration).
**Reference:** ✔ EU-OSHA, "Case study: Multi-axis robots for assembly automation and autonomous
guided vehicles in manufacturing (ID4)," 2023.
https://healthy-workplaces.osha.europa.eu/sites/hwc/files/hwc/publication/4Multi-axis-robots-for-assembly-guided-vehicles-manufacturing_en.pdf

---

## Electronics — PCB test handling and sorting
**Control strategy:** Position control (pick, place and sort) with barcode/ID scanning and
tester I/O.
**HRI type:** Supervisory (coexistence). Operators supply and remove trays.
**Key technical requirements:** gripper selection (Robotiq 2F-85); scanner integration;
handshake with the test station; pass/fail sorting logic; ESD-safe handling.
**Course relevance:** Topics 6 (programming & logic), 9 (sensing/ID), 10 (integration &
commissioning).
**Reference:** ◐ Bruce, L. (Robotiq), "Cobot Boosts Output by 33 Percent," *ASSEMBLY*,
1 Jul 2025. Sennheiser, Albuquerque NM: a UR5 (later also a UR5e) runs the PCB test cell,
reporting about 33% more boards tested per year.
https://www.assemblymag.com/articles/99366-cobot-boosts-output-by-33-percent

---

## Electronics & general assembly — Screwdriving / fastening
**Control strategy:** Position control to the hole, with torque/angle control in the
screwdriving tool. Compliance or force sensing is used for hole-finding and seating.
**HRI type:** Sequential or cooperation (operator and cobot at the same bench).
**Key technical requirements:** screw feeder and tool integration; torque/angle logging for
traceability; hole location accuracy (user frames, vision); risk assessment, because a
rotating tool on a cobot changes the hazard.
**Course relevance:** Topics 2 (frames), 7 (tooling), 3 (contact/force), 5 (task-based risk
assessment).
**Reference:** ○ Universal Robots, "Assembly, insertion and screwdriving" application pages;
Panorama Antennas UR5e and Robotiq screwdriving (*ASSEMBLY*); PSA Sochaux UR10 ergonomic
screwdriving (UR blog). Search summaries only, **not opened**.

---

## Finishing — Force-controlled sanding, polishing and deburring
**Control strategy:** **Explicit force control.** An outer force loop (PIV, or P +
feed-forward) sits over the robot's velocity loop, regulating normal force in Z while XY
follows the path. Alternatives are the UR10e's built-in force mode, or an external pneumatic
active contact flange for dynamic force regulation.
**HRI type:** Supervisory (coexistence). The operator loads parts and monitors the cell.
**Key technical requirements:**
- wrist F/T sensor (OnRobot HEX) or built-in force sensing
- force-loop tuning: settling time, force error, stability on stiff surfaces
- adapting reference force and feed rate to the material
- tool TCP and surface frames
- knowing when built-in cobot force control is too slow for highly dynamic contact
**Course relevance:** **Topic 3 (force control)** directly. Topic 4 (impedance) for contact
transitions. Topic 2 (TCP). A natural SLO 6 lab: measure force error and settling time while
varying the gains.
**Reference:**
- ✔ Pérez Ubeda, Gutiérrez Rubert, Zotovic Stanisic, Perles Ivars, "Behavioural Study of the
  Force Control Loop Used in a Collaborative Robot for Sanding Materials," *Materials*
  14(1):67, 2020/2021, doi:10.3390/ma14010067. UR3 with OnRobot HEX-EB165 F/T sensor; sanded
  Al, steel, brass, wood and PVC with a mean force error of 0.32%.
- ✔ Gadringer, Gattringer, Mueller, "Assessment of force control for surface finishing – an
  experimental comparison between Universal Robots UR10e and FerRobotics active contact
  flange," *Mechanical Sciences* 13(1):361–370, 2022, doi:10.5194/ms-13-361-2022. The ACF
  gave much shorter settling times than the UR10e's built-in force control in dynamic
  scenarios.

---

## Aerospace — Drilling, sealing and fastening of fuselage/structural panels
**Control strategy:**
- position control for approach
- **closed-loop clamping force** (load cell, about 1000 N target, in ACME)
- passive self-normalization to the surface
- multimodal perception monitoring a shared, unfenced workspace (LABOR), in effect separation
  monitoring
**HRI type:** Simultaneous (cooperation). Humans and cobots share the cell with no barrier,
under perception-based monitoring.
**Key technical requirements:**
- positional accuracy of about 0.2 mm and surface-normal alignment of about 0.3°
- clamping reaction forces near the arm's payload and stiffness limits
- end-effector design (vacuum clamping, multi-DOF positioning)
- accurate frames and registration to the part
- perception for safety
- digital-twin integration
**Course relevance:** Topics 2 (frames/registration), 3 (force), 7 (EOAT design), 8 (shared
workspace), 5 (safety monitoring). This is the most demanding application class in the survey.
**Reference:**
- ✔ Lettera & Natale, "An Integrated Architecture for Robotic Assembly and Inspection of a
  Composite Fuselage Panel with an Industry 5.0 Perspective," *Machines* 12(2):103, 2024,
  doi:10.3390/machines12020103.
- ✔ Kazemiesfahani, Dilfanian, Monsarrat, Hajzargarbashi, "Design, Analysis, and Prototyping
  of a Multifunctional Digital Twin-Enabled Aerospace Drilling End-Effector Deployable by a
  Collaborative Robot," *Sensors* 25(24):7504, 2025, doi:10.3390/s25247504. Mounted on a UR10e;
  mean position error 0.19 mm, normality deviation 0.29°.
- ○ Leads: GKN Aerospace/Fokker cobot applications (SAE 2017-01-2091); Georgia Tech
  demonstration-trained Sawyer drilling/fastening (AIAA SciTech 2021).

---

## High-mix, low-volume manufacturing — Precision collaborative assembly
**Control strategy:** Not specified in the abstract. The task requires sub-centimeter-precision
assembly in a shared cell.
**HRI type:** Simultaneous (collaboration/cooperation) in a flexible cell.
**Key technical requirements:** flexibility for product mix; sub-cm precision; safety and
productivity balanced together; academic–industry integration lessons.
**Course relevance:** Topics 8 (workspace design), 10 (commissioning, industry case study).
**Reference:** ✔ Chen, T., Huang, Z., et al. (16 authors incl. T. Bretl), "Insights from an
Industrial Collaborative Assembly Project: Lessons in Research and Collaboration,"
arXiv:2205.14340, ICRA 2022 Workshop on Collaborative Robots and the Work of the Future.

---

## Cross-sector — Contact-rich assembly and hand guiding (peg-in-hole, insertion)
**Control strategy:** **Impedance/admittance control.** Variable impedance is used when contact
conditions change. Hand guiding (an ISO/TS 15066 mode) is used for teaching and for
co-manipulating heavy parts.
**HRI type:** Simultaneous (collaboration). The operator guides or fine-tunes while the cobot
bears the load.
**Key technical requirements:** joint-torque or F/T sensing; impedance gain selection and
stability; limiting speed and power during physical contact.
**Course relevance:** **Topic 4 (impedance control)**, Topic 3, Topic 5 (hand-guiding mode).
**Reference:**
- ✔ Ghanbarzadeh & Najafi, "Safe Physical Human-Robot Interaction through Variable Impedance
  Control based on ISO/TS 15066," arXiv:2311.13814, 2023 (journal ref.: *Int. J. Interact.
  Des. Manuf.*, 2024). A variable-impedance controller that respects PFL limits while allowing
  higher speeds.
- ✔ Matheson2019 (impedance/admittance among the main control approaches).
- ○ The search summary reported that screw fastening and peg-in-hole make up 27% and 33% of
  assembly jobs. The source was not opened; do not cite.

---

## Cross-sector — Shared-workspace safety: speed & separation monitoring
**Control strategy:** SSM. Robot speed is scaled or stopped based on the measured
human–robot separation, using the ISO/TS 15066 protective separation distance (operator speed,
robot speed, reaction and stopping time, sensor uncertainty, intrusion distance).
**HRI type:** Cooperation (same space and time) with external sensing.
**Key technical requirements:** area scanners or vision; stopping-time and stopping-distance
characterization; position uncertainty; validation testing.
**Course relevance:** Topics 5 (safety standards), 8 (workspace geometry & separation
distances). A good computational exercise on the 2DOF model: stopping distance vs. speed.
**Reference:** ✔ Marvel & Norcross, "Implementing Speed and Separation Monitoring in
Collaborative Robot Workcells," *Robotics and Computer-Integrated Manufacturing* 44:144–155
(published online Aug 2016), doi:10.1016/j.rcim.2016.08.001.

---

## Life sciences — Laboratory and clinical sample handling
**Control strategy:** Position control for sample and tube handling, with instrument
integration (centrifuges, dosing systems).
**HRI type:** Coexistence / supervisory in space-constrained labs without guarding.
**Key technical requirements:** precise small-payload handling; integration with lab
instruments and scheduling software; compact footprint; cleanliness; regulatory validation
for medical/pharma contexts.
**Course relevance:** Topics 6, 10 (integration), and Topic 10 case studies (non-manufacturing
sectors).
**Reference:** ◐ Campbell, J., "Collaborative robots in laboratory automation," Universal
Robots blog, 13 Dec 2023:
- Copenhagen University Hospital Gentofte: UR5e for blood sample sorting and centrifugation
- Labman MultiDose: UR3e for drug-discovery sample preparation

https://universal-robots.com/blog/collaborative-robots-in-laboratory-automation

---

## Automotive & industrial — Vision-guided quality inspection
**Control strategy:** Position control to present a camera or sensor at inspection poses, with
2D/3D vision decision logic.
**HRI type:** Coexistence / supervisory (inline station).
**Key technical requirements:** camera/sensor calibration to the robot (hand-eye); lighting;
inspection pose repeatability; pass/fail logic and data logging.
**Course relevance:** **Topic 9 (machine vision & sensing)**, Topic 2 (frames, hand-eye
calibration).
**Reference:**
- ○ Bilstein (Keyence/Cognex on cobots), Kibele PIMS (UR + LMI Gocator 3D car-body inspection),
  Comprehensive Logistics (UR10 engine sub-assembly inspection), TrueLight seat inspection
  (Automate case study returned HTTP 403). Search summaries / trade press, **not opened**.
- ◐ The EU-OSHA ID5 sewing case also includes cobot-performed seam QC (above).

---

## Implications for Course Content

| Application domain | Technical skill required | Course topic (SLO table #) |
|---|---|---|
| Finishing (sanding/polishing/deburring) | Explicit force control; F/T sensing; force-loop tuning (settling, error) | 3 Force control; 2 Frames & TCP |
| Contact-rich assembly, insertion, hand guiding | Impedance/admittance control; gain selection; physical HRI | 4 Impedance control; 3 Force control |
| Aerospace drilling / fastening / sealing | Clamping-force control; surface normal alignment; sub-mm registration; EOAT design | 2 Frames; 3 Force; 7 Tooling; 8 Workspace |
| Ergonomic lifting & hold-for-inspection | PFL limits by body region; speed vs. force trade-off; risk assessment | 5 HRC safety standards; 8 Workspace design |
| Shared-workspace cells (any sector) | SSM separation distance; stopping time/distance; sensing | 5 Safety; 8 Workspace; 1 Dynamics (stopping) |
| CNC machine tending | Gripper/fixture design; tray frames; machine I/O handshakes; unfenced-cell safety config | 6 Programming; 7 Payload & tooling; 10 Commissioning |
| Arc welding | Torch TCP calibration; path teaching; task-hazard risk assessment | 2 Frames & TCP; 6 Programming; 5 Safety |
| Palletizing | Payload/CoG settings; vacuum EOAT; pattern generation; reach & cycle time | 7 Payload & tooling; 6 Programming; 8 Workspace |
| PCB test / electronics handling | Pick-place-sort logic; scanner & tester integration | 6 Programming; 9 Sensing; 10 Commissioning |
| Screwdriving / fastening | Tool integration; torque logging; hole localization | 7 Tooling; 2 Frames; 3 Force |
| Vision-guided inspection | Hand-eye calibration; inspection poses; pass/fail logic | 9 Vision & sensing; 2 Frames |
| Lab / clinical automation; HMLV assembly | Instrument/cell integration; flexibility; validation | 10 Applications & commissioning |

### Implications for the 10-week sequence
1. **Force and impedance control are where cobots are technically distinctive and most
   demanding.** Finishing, insertion, hand guiding and aerospace clamping all depend on them.
   The published experiments (Pérez Ubeda 2020; Gadringer 2022) measure force error and settling
   time while varying gains. That is a ready-made SLO 6 lab design for Topics 3–4 on the UR5e
   (built-in F/T sensing and force mode). This strengthens the Pillar 2 (technical necessity)
   case.
2. **Safety in deployment is quantitative, not just procedural.** The EU-OSHA lifting case shows
   the real trade-offs:
   - the cobot had to be slowed to meet force limits
   - permissible force depends on the body region exposed
   - production rate set a lower bound on speed

   SSM depends on stopping time and distance (Marvel & Norcross). Topic 5 should include a
   calculation lab (PFL thresholds; SSM distance from stopping behaviour, linked to Topic 1
   dynamics), not only standards reading.
3. **Most real deployments are coexistence/sequential and rely on position control plus
   integration.** Machine tending, palletizing, PCB testing and welding dominate trade
   evidence; Matheson2019 reports that the main categories are assembly and human assistance.
   They need TCP/payload setup, EOAT, I/O handshakes and commissioning (Topics 2, 6, 7, 10).
   This matches CQ1 (integration demand). It also tempers the "PLC out of scope" decision: at
   minimum, digital-I/O handshaking with machines belongs in Topic 6 or 10.
4. **Check the standards baseline.** Haghighi2025 cites the collaborative modes under
   **ISO 10218-2:2025**. Confirm whether the 2025 revision of ISO 10218-1/-2 now incorporates
   ISO/TS 15066 content, and update Topic 5 and the SLO framework references accordingly.

## Leads (not verified)
- J. Intell. Robot. Syst. 2024, doi:10.1007/s10846-024-02141-z: literature review + practitioner
  survey; search summary says few applications are truly collaborative (behind login).
- J. Intell. Manuf. (2023/24), doi:10.1007/s10845-023-02137-w: systematic review of cobot
  design/programming/operation, 32 papers (behind login).
- Borboni et al., *Machines* 11(1):111, 2023: AI in cobots for industrial applications.
- Lucci et al. (Politecnico di Milano): combining SSM with PFL.
- *ASSEMBLY*, "Cobots can weld" (#97761) and "Screwdriving with cobots" (#97577): safety caveats.
- Chalmers thesis: UR3 in a PCB test station (odr.chalmers.se).
