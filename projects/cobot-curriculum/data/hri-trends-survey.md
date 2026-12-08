---
project: cobot-curriculum
type: data
date: 2026-12-08
tags: [cobot-curriculum, hri-trends, factor-c, literature]
related:
  - "[[Existing Course Survey]]"
  - "[[Industry Needs Assessment]]"
  - "[[UR5e Capability Inventory]]"
git_commit: f7f4095
---
# HRI and Collaborative Robotics Trends Survey (Factor C)

## Purpose
Identify where human-robot interaction (HRI) and collaborative robotics are heading
(2020–2026). The goal is to decide which forward-looking topics belong in a 10-week
UR5e senior elective and which belong in the paper's "future directions" section.
Supports CQ3 (what other courses cover) and CQ4 (lecture-lab sequence).

## Method
- **Searches run (2026-12-08):** HRI/cobot trend reviews 2024–2025; learning from
  demonstration (LfD) and imitation learning for cobots (incl. an IEEE Xplore site
  query); digital twins for HRC; large language models (LLMs) in HRC; vision-language-action
  (VLA) models and Physical AI; AR/XR for HRC; ISO 10218:2025; cognitive/ergonomic
  HRC and Industry 5.0; variable impedance control; mobile manipulation; ROS 2 /
  UR driver; IFR cobot installation statistics; UR AI Accelerator and high-mix
  manufacturing.
- **Source mix:** peer-reviewed reviews (Frontiers, MDPI, JMS, RCIM, IEEE T-RO),
  arXiv preprints, standards trade press (A3, The Robot Report), and vendor material.
  Vendor sources are marked as such.
- **Verification level:** references were found from search results and abstracts.
  **Full texts have not been read yet.** Before any reference is cited in the paper,
  check its bibliographic details and claims against the full text. The `site:ieeexplore.ieee.org`
  query returned no IEEE pages directly, so the IEEE items below were found through
  arXiv or library catalogs.
- **Factor A cross-reference:** counts come from `job-postings-coded.md` (N = 25),
  using category codes (C, F, H, J, K, …) where one fits. Where no category fits,
  counts come from keyword searches of `job-postings-raw.md` with each match checked
  by hand. Posting numbers are listed so the counts can be audited.

### Maturity scale
- **Mainstream:** shipped in standard cobot products or workflows and used by
  typical integrators today.
- **Early industry:** commercial products or pilots exist, but adoption is limited
  to leading firms and specialist roles.
- **Research:** mostly academic prototypes and case studies.

### Course relevance scale
- **Core:** belongs in the 10 lecture + 10 lab first offering.
- **Elective topic:** one lecture segment, optional lab extension, or project option.
- **Future course:** awareness only in this course; a fuller treatment belongs in a
  later course or a "future directions" lecture.

---

## Integrated collaborative safety: ISO 10218:2025 and risk-based application design
**Maturity:** mainstream
**Engineer capability required:** Choose and justify collaborative operating modes
(power and force limiting, speed and separation monitoring, hand guiding, safety-rated
monitored stop). Run an application-level risk assessment, configure safety-rated
limits (forces, speeds, joint/TCP limits, safety planes), and validate them by
measurement. Know the new split: ISO 10218-1 covers manufacturers and ISO 10218-2
covers integrators and applications. Note the added functional-safety and cybersecurity
content, and the end-effector and manual load/unload guidance.
**In job postings (Factor A):** yes. Safety and standards (C) appear in 12/25
postings (59% of engineer postings). Cobot-specific HRC (J) appears in 5/25.
ISO/TS 15066 is named only once (P13).
**Course relevance:** **Core.** The 2025 revision folds ISO/TS 15066 into ISO 10218-2,
so the course should teach from the 2025 text. That makes it current on day one.
Employers ask for general machine-safety skills, so this content should be framed as
risk assessment applied to a cobot cell, not as a separate cobot topic.
**Reference:** ISO 10218-1/-2:2025 (trade summaries: The Robot Report, "ISO 10218
industrial robot safety standard receives major overhaul," 2025; MMH/A3, "Industrial
robot safety standards get major updates for 2025"). Element-by-element comparison of
ISO/TS 15066 and ISO 10218:2025: arXiv 2602.17822 (2026 preprint). Trend context:
scoping review of cobots in industry, *Frontiers in Robotics and AI* (2025),
doi:10.3389/frobt.2025.1605682. That review finds safety becoming the central research focus.

## Force/torque sensing and compliant (impedance/admittance) control
**Maturity:** mainstream for built-in force modes (e.g., UR e-Series tool-flange
F/T sensor, force mode, freedrive). Early industry for variable or learned impedance
and for adaptive contact-rich assembly.
**Engineer capability required:** Understand impedance and admittance models,
stiffness and damping selection, and force-mode programming. Read and filter F/T signals
and apply them to contact tasks such as insertion, polishing, and part seating.
Understand the stability limits of interaction control.
**In job postings (Factor A):** yes (5/25 for J). Explicit force-sensing or
force-control language appears in 4/25 (P3, P11, P13, P21). All are engineer-tier.
**Course relevance:** **Core** at the level of constant impedance and UR force mode.
This is a key difference between a cobot and an industrial arm, and the UR5e has
the hardware built in. Variable or learned impedance is an **elective topic**.
**Reference:** Abu-Dakka & Saveriano, "Variable Impedance Control and Learning—A
Review," *Frontiers in Robotics and AI* 7 (2020), doi:10.3389/frobt.2020.590681.
Sharifi et al., "Impedance Variation and Learning Strategies in Human-Robot
Interaction," *IEEE Transactions on Cybernetics* (2021).

## AI-enabled perception and vision-guided cobots
**Maturity:** mainstream for 2D/3D vision-guided pick, locate, and inspect.
Early industry for deep-learning perception, AI quality inspection, multimodal sensor
fusion, and anticipatory or proactive collaboration.
**Engineer capability required:** Do camera-robot (hand-eye) calibration, frame
transforms from the camera to the TCP, and object localization. Integrate a vision
system (Cognex, Keyence, OpenCV) with robot programs, and understand where learned
detectors (e.g., YOLO-class models) fit and fail.
**In job postings (Factor A):** yes. Machine vision and sensing (H) appear in 12/25
postings, including 65% of engineer postings. Deep-learning perception (YOLO, neural
networks, PyTorch, "AI-powered quality") appears in 4/25 (P3, P4, P7, P10).
**Course relevance:** **Core** for vision-guided pick-and-place with calibrated frames.
Vision is the skill that most clearly separates engineer from technician postings.
Learned perception is an **elective topic**.
**Reference:** Review of computer vision and AI in collaborative robots, *Applied
Sciences* 15(14):7905 (MDPI, 2025). It identifies multimodal fusion, anticipatory
collaboration, explainable AI, and real-time adaptive planning as trends.

## Simulation, offline programming, digital twins, and virtual commissioning
**Maturity:** mainstream for offline programming (OLP) and cell simulation (RoboDK,
URSim, Visual Components). Early industry for virtual commissioning and live
digital twins. Research for human-centric digital twins (operator state modeled
in the twin).
**Engineer capability required:** Build a cell model, program offline and deploy to
hardware, and check reachability, cycle time, and collisions in simulation. Understand
the difference between a model, a digital shadow, and a digital twin, and know the
sim-to-real gap.
**In job postings (Factor A):** yes. Simulation/OLP (F) appears in 10/25 postings.
Explicit "digital twin" or "virtual commissioning" appears in 3/25 (P9, P12, P17).
Isaac Sim/Omniverse appears in 3/25 (P3, P4, P12).
**Course relevance:** **Core** for URSim/RoboDK offline programming and cycle-time
analysis. **Elective topic** for digital twins and virtual commissioning, which suit
a capstone-style project. **Future course** for human-centric digital twins.
**Reference:** Krupas, Kajati, Liu & Zolotova, "Towards a Human-Centric Digital Twin
for Human–Machine Collaboration: A Review on Enabling Technologies and Methods,"
*Sensors* 24(7):2232 (2024). Shaaban, Carfì & Mastrogiovanni, digital twins in HRC
perspective, arXiv 2311.02421 (2023). Elbasheer et al., *IET Collaborative
Intelligent Manufacturing* (2023).

## Flexible automation for high-mix, low-volume (small-batch) production
**Maturity:** mainstream. This is the main business case for cobots. IFR reports about
66,000 cobot installations in 2025, about 11% of all industrial robot installs, though
the exact data year should be checked against the World Robotics report. Vendors
position new products (e.g., UR15, OptiMove motion planning) around high-mix lines.
**Engineer capability required:** Choose which tasks to automate, design a quick-changeover
cell (EOAT swaps, fixtures, parametric programs), and analyze cycle time,
takt, OEE, and ROI. Plan redeployment and human-robot task allocation for small batches.
**In job postings (Factor A):** yes, though rarely stated as a trend. Process methods
(I) appear in 8/25, EOAT (E) in 8/25, and commissioning (G) in 15/25. "High-mix /
low-volume" is named once (P4). The context in P9 and P11 describes the same setting
(robot-tended CNC, AGV/AMR/cobot material flow).
**Course relevance:** **Core** as the framing for application labs and the final
project, such as machine tending, kitting, and palletizing with changeover. This matches
WA demand for process methods, which appear in 43% of WA postings.
**Reference:** IFR World Robotics 2025 / IFR President's Report 2026 (ifr.org).
NVIDIA case study "Universal Robots accelerates cobot development with NVIDIA" and
Automation World coverage of the UR15 at Automate 2025 (vendor sources).

## Learning from demonstration (kinesthetic teaching, imitation learning)
**Maturity:** mainstream for hand-guided waypoint teaching (freedrive). Early industry
for trajectory-level LfD such as dynamic movement primitives (DMPs) and probabilistic
movement primitives, plus skill generalization. Research to early industry for
learned imitation policies trained on teleoperation data.
**Engineer capability required:** Collect demonstrations (kinesthetic or teleoperated),
represent and generalize trajectories (DMPs, GMM/GMR), handle contact-rich segments
with force information, and evaluate whether a learned skill can be repeated and is safe.
**In job postings (Factor A):** yes, but narrowly. Imitation learning or teleoperation
data collection appears in 2/25 (P3, P4). Both are WA aerospace postings (Blue Origin,
Janicki). AI/robot learning (K) as a whole appears in 5/25.
**Course relevance:** **Elective topic.** One lecture plus a lab extension: teach by
freedrive, record the trajectory, fit a DMP, and replay it at new goals. This works on
a UR5e through RTDE and Python. It is a good bridge from classic programming to
robot learning.
**Reference:** Barekatain, Habibi & Voos, "A Practical Roadmap to Learning from
Demonstration for Robotic Manipulators in Manufacturing," arXiv 2406.07678 (2024),
later published in *Robotics* (MDPI). Sosa-Ceron et al., LfD in human–robot
collaborative scenarios survey, *Robotics* (2022). Rozo et al., "Learning Physical
Collaborative Robot Behaviors From Human Demonstrations," *IEEE Transactions on
Robotics* 32(3):513–527 (2016).

## Robot foundation models, VLA models, and "Physical AI"
**Maturity:** research to early industry. Vendor platforms exist, such as the UR AI
Accelerator (NVIDIA Isaac Manipulator, Jetson AGX Orin, ROS 2) and NVIDIA Isaac
GR00T. Industrial readiness is still being assessed.
**Engineer capability required:** Build data pipelines (teleoperation, synthetic data),
fine-tune and evaluate policies, use sim-to-real workflows (Isaac Sim/Lab), deploy on
the edge, and design safety envelopes around learned policies. This requires Python
and PyTorch.
**In job postings (Factor A):** yes, but concentrated. VLA, foundation-model, or
Physical AI language appears in 3/25 (P3, P4, P12). Reinforcement learning appears
in 3/25 (P3, P4, P12). All three are engineer-tier WA postings.
**Course relevance:** **Future course.** Cover it in one "future directions" lecture
segment, possibly with a demonstration. Hands-on policy training is beyond a 10-week
senior elective and beyond the current lab compute. Watch this trend: it is the
fastest-moving item here and the most likely to reach postings by about 2030.
**Reference:** "Human Centric General Physical Intelligence for Agile Manufacturing
Automation," arXiv 2508.11960 (2025; *Advanced Engineering Informatics*). Sapkota
et al., "Vision-Language-Action Models: Concepts, Progress, Applications and
Challenges," arXiv 2505.04769 (2025; *Information Fusion*).

## ROS 2 and open robot software stacks
**Maturity:** mainstream in robotics R&D and startups. Early industry in production
cells, where OEM languages still dominate. The official UR ROS 2 driver (UR, PickNik,
FZI) with MoveIt 2 support is mature and actively maintained.
**Engineer capability required:** Work with nodes, topics, services, and actions,
ros2_control, MoveIt 2 motion planning, URDF/TF frames, and perception pipelines.
Integrate a cobot with external sensors and AI components.
**In job postings (Factor A):** yes (4/25: P3, P11, P12, P20). Python appears in
10/25.
**Course relevance:** **Elective topic.** Offer one lab variant that drives the UR5e
through the ROS 2 driver and MoveIt 2 instead of PolyScope. This supports the
multi-vendor, transferable-skills finding from Factor A. It is not core, because
most postings ask for OEM-pendant and PLC integration.
**Reference:** Universal Robots ROS 2 Driver, docs.ros.org/ur_robot_driver and
GitHub UniversalRobots/Universal_Robots_ROS2_Driver. The Robot Report, "ROS 2 driver
available for UR cobot arms."

## Human-centric (Industry 5.0) collaboration: ergonomics, intention prediction, trust, cognitive load
**Maturity:** research. Some early industry tools exist for ergonomic assessment.
The field is moving from HRI to collaboration to teaming, with personalized and
adaptive robot behavior.
**Engineer capability required:** Allocate tasks between human and robot, design
workcells for ergonomics (RULA/REBA-informed), and understand human-in-the-loop
metrics (cognitive workload, trust, fluency). Know the basics of intention and motion
prediction and why they matter for speed and separation monitoring.
**In job postings (Factor A):** no. Ergonomics, human factors, intention prediction,
and trust appear in 0/25.
**Course relevance:** **Elective topic** for ergonomic task allocation and workcell
design. It fits the cell-design lab and ABET SLO 4 (ethics/impact) and SLO 5
(teamwork). **Future course** for intention prediction and adaptive behavior.
This is a clear gap between academia and industry: research emphasizes it but
employers do not ask for it yet. That gap is itself a finding for the paper.
**Reference:** Lorenzini et al., "Ergonomic human-robot collaboration in industry:
A review," *Frontiers in Robotics and AI* (2023). Fant-Male & Pieters, "A Review of
Personalisation in Human-Robot Collaboration and Future Perspectives Towards
Industry 5.0," arXiv 2506.20447 (2025). Bahraini et al., "Human behaviour and
intention prediction for industrial human robot collaboration," *Journal of
Manufacturing Systems* (2026).

## Natural-language and LLM interfaces for cobots
**Maturity:** research. Frameworks and case studies exist for LLM-based task
planning and voice instruction in collaborative assembly, but there are no
large-scale deployments.
**Engineer capability required:** Map natural-language instructions to robot
skills and APIs, ground language in perception, add guardrails and verification
between LLM output and motion commands, and design human-in-the-loop correction.
**In job postings (Factor A):** no (0/25). P9 mentions AI coding agents, but that
is software tooling, not a robot interface, and it was coded 0 for K.
**Course relevance:** **Future course.** Mention it in a future-directions lecture.
An optional student project could use an LLM to generate URScript or call RTDE
under strict review, which gives a hands-on example of verifying AI output.
**Reference:** Lim et al., "Enhancing Human-Robot Collaborative Assembly in
Manufacturing Systems Using Large Language Models," IEEE CASE 2024 (arXiv 2406.01915).
Sadeqi Bajestani et al., scoping review of LLMs and human-in-the-loop in smart
manufacturing, *Journal of Manufacturing Systems* (2026).

## AR/XR interfaces for cobot programming and safety visualization
**Maturity:** research to early industry. Many prototypes show robot intent, safety
zones, and trajectories in AR. Few products exist.
**Engineer capability required:** Register AR frames to robot frames, visualize
planned motion and safety zones, and evaluate interfaces with usability and
workload methods.
**In job postings (Factor A):** no (0/25).
**Course relevance:** **Future course.** Cover it in the future-directions lecture
only. It suits a graduate HRI course better.
**Reference:** Chang & Hayes, AR for human–robot collaboration survey, *Machines*
12(8):540 (2024). De Pace et al., systematic review of AR interfaces for
collaborative industrial robots, *Computers & Industrial Engineering* (2020).

## Mobile manipulation (cobot on AMR)
**Maturity:** early industry. Vendors including ABB describe it as heading toward
mainstream in 2026. Adoption forecasts are mixed: Interact Analysis cut its AMR
forecast in 2025.
**Engineer capability required:** Localize the base and re-reference the arm,
integrate fleet orchestration and safety for moving bases, and handle the energy
and integration trade-offs.
**In job postings (Factor A):** marginal. AMR/AGV appears in 4/25 (P9, P12, P19,
P24), and only P12 names mobile manipulation explicitly.
**Course relevance:** **Future course.** There is no mobile base in the lab. Mention
it under future directions.
**Reference:** A3 Industry Insights, "The rise of mobile manipulators: AI-enabled
robots find place in more applications." ABB, "Key cobot trends shaping 2026"
(vendor). The Robot Report 2026 outlook.

---

## Summary table

| Trend | Maturity | Factor A (n/25) | Course relevance |
|-------|----------|-----------------|------------------|
| Integrated collaborative safety (ISO 10218:2025) | Mainstream | C 12; J 5 | Core |
| F/T sensing and impedance/force control | Mainstream (built-in) / early (learned) | J 5; force 4 | Core (basic) / elective (variable) |
| AI-enabled perception, vision-guided cobots | Mainstream / early (deep learning) | H 12; DL 4 | Core (vision) / elective (DL) |
| Simulation, OLP, digital twin, virtual commissioning | Mainstream (OLP) / early (DT, VC) | F 10; DT/VC 3 | Core (OLP) / elective (DT) |
| High-mix, low-volume flexible automation | Mainstream | I 8; E 8; G 15 | Core (application framing) |
| Learning from demonstration | Mainstream (freedrive) / early (LfD) | IL 2; K 5 | Elective |
| Foundation models, VLA, Physical AI | Research → early industry | 3 | Future course |
| ROS 2 / MoveIt 2 | Mainstream R&D / early production | 4 | Elective |
| Human-centric HRC (ergonomics, intent, trust) | Research | 0 | Elective (ergonomics) / future |
| LLM / natural-language interfaces | Research | 0 | Future course |
| AR/XR interfaces | Research → early | 0 | Future course |
| Mobile manipulation | Early industry | AMR 4; MM 1 | Future course |

## Implications for Course Scope

**Include in the first offering (core).** Five trends are mature, in demand, and
can be taught on the UR5e:
1. **Collaborative safety under ISO 10218:2025.** Teach risk assessment, PFL/SSM
   mode selection, and safety-configuration validation. Using the 2025 edition,
   which absorbs ISO/TS 15066, is a currency argument for the paper.
2. **Force/torque sensing and compliant control** (UR force mode, impedance basics).
   This is the main technical feature that sets a cobot apart from an industrial arm.
3. **Vision-guided manipulation** with calibrated camera-robot frames. This is the
   strongest engineer-tier signal in Factor A (65% of engineer postings).
4. **Offline programming and simulation** (URSim/RoboDK) with cycle-time analysis.
5. **High-mix, low-volume application design** as the organizing theme for labs
   and the final project: changeover, EOAT, takt/OEE, and task allocation.

**Elective topics (one lecture segment or optional lab extension).** Learning from
demonstration (freedrive to DMP), ROS 2/MoveIt 2 control of the UR5e, digital twins
and virtual commissioning, learned perception, and ergonomic task allocation. These
match the minority but growing postings (K = 5/25, concentrated in WA). They let
strong students reach toward robot-learning roles without displacing core
integration content.

**Future directions only (paper section plus one survey lecture).** VLA, foundation
models, and Physical AI; LLM interfaces; AR/XR; human-centric digital twins;
intention prediction; mobile manipulation. These are either research-stage or
missing from postings, or they need hardware and compute the lab lacks.

**Findings for the paper.**
- **The academic-industry trend gap is measurable.** Research reviews emphasize
  human-centric, cognitive, and AI-driven collaboration (Industry 5.0), but 0/25
  postings ask for ergonomics, trust, LLM, or AR skills. Postings still center on
  integration (programming, PLC, commissioning at 60% each). A first offering should
  follow industry demand and use future-directions content to reflect research.
- **Robot learning demand is real but regional and concentrated.** All 3 VLA and
  Physical AI postings are WA engineer roles (Blue Origin, Janicki, Accenture). This supports an
  elective-depth LfD module as a WA-specific differentiator. It does not support
  making it core.
- **Built-in cobot sensing changes what "core" means.** F/T-based compliant control
  is rare in postings (J = 5/25) but standard on the platform. It should be core
  because it is the conceptual foundation of later trends (learned impedance,
  contact-rich LfD, safe learned policies), not because postings ask for it.
- **Re-check in roughly 2 years.** The VLA and LLM items are the fastest-moving.
  The CQ5 framework should include a periodic trend-scan step, such as rerunning this
  survey and the Factor A search every two years, to move topics from future to
  elective to core.

## Open items
- Read the full texts of the key references before citing them, especially the 2026
  preprints (arXiv 2602.17822) and the JMS 2026 reviews, whose details came from
  search snippets.
- Confirm the IFR cobot share figure and its data year against the World Robotics
  report.
- Get the ISO 10218-2:2025 text, or ANSI/A3 R15.06-2025, for lecture content.
- Map elective topics against the [[UR5e Capability Inventory]] (RTDE access, F/T
  bandwidth, camera mounting).
