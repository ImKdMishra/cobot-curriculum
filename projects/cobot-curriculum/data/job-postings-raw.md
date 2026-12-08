---
project: cobot-curriculum
type: data
date: 2026-12-08
source: job postings (Indeed, LinkedIn)
tags: [cobot-curriculum, industry-needs, job-postings]
---
# Raw Job Posting Data — Industry Needs Assessment

Collected: 2026-12-08
Target: 20-30 postings
Search terms used: see sections below

---

## Collection Summary
- Total postings: 25
- Washington state: 14 (Postings 1–14)
- National (non-WA): 11 (Postings 15–25)
- Searches run:
  - Indeed, WA: `collaborative robot` (5 collected), `cobot` (5), `UR5 robot` (0 results), `UR10 robot` (0 results), `"Universal Robots"` (3 new + 1 repeat), `"human-robot collaboration" engineer` (0 relevant — all noise)
  - LinkedIn, WA (geoId 103977389): `collaborative robot`, `cobot engineer`, `UR5 automation`, `"Universal Robots" engineer` (1 collected — guest-view throttling)
  - Indeed, national: `"Universal Robots"` (5 collected); `cobot` — blocked by bot check
  - LinkedIn, national: `"Universal Robots" engineer` (1), `Teradyne Robotics Universal Robots` (0 — sales/manager roles only), `cobot engineer` (4), `collaborative robot integration engineer` (1)
- Notes:
  - **Indeed:** Opening a job's own page (`/viewjob`) triggered a sign-in/bot-detection redirect, so postings were read from the search-results side pane instead. After ~25 page loads Indeed returned a Cloudflare "Additional Verification Required" page; national `cobot` and `collaborative robot` queries were not run. Not bypassed.
  - **LinkedIn:** No sign-in used. Search results load in guest mode; individual job pages load for guests but hit an auth wall after a few consecutive views. Plain `location=Washington State` resolves to Washington, DC; used geoId instead.
  - **Thin/zero results:** UR5 and UR10 model-number queries returned 0 in WA on Indeed. "Human-robot collaboration" returned only noise (IT, cloud, structural engineering). Cobot model numbers do not appear in WA postings; brand name ("Universal Robots") does.
  - **Keyword false positives:** "Cobot" is also a Seattle company name (Robotics Data Collection Operator roles). Teradyne and Universal Logistics matched on boilerplate/company name. Several reviewed postings were excluded as off-target (agtech rovers, AMR/warehouse, semiconductor ATE, structural). These are recorded inline.
  - **Role mix:** 25 postings = ~8 technician/programmer roles, ~13 engineer roles (manufacturing/automation/controls/robotics), ~4 senior/principal/staff roles. WA set skews to aerospace/defense (Blue Origin ×3, Janicki ×2), AWS hardware manufacturing (×2), and robotics startups.
  - **Odd DOM entries:** Indeed result lists contained a few duplicate cards with synthetic-looking job keys (e.g. `890abcdef0123456`, `456789abcdef0123`). Ignored; only cards visible on the page were used.
  - Extraction is close paraphrase / bulleted condensation of each posting, not full verbatim text; EEO, benefits, and pay boilerplate omitted.

---

## Search Batch 1 — Indeed, Washington State

### Query: q=collaborative+robot, l=Washington State (~100 results; many loosely related — software, lab, agtech)

## Posting 1
**Source:** Indeed
**Location:** Seattle, WA
**Role title:** Robot Deployment Technician
**Company:** Reflection Robotics
**Date seen:** 2026-12-08
**URL:** https://www.indeed.com/viewjob?jk=0d87609fae939d14
**WA state:** yes

### Responsibilities (verbatim or close paraphrase)
- Maintain, calibrate, and troubleshoot robots in the Seattle office to keep the fleet ready for engineering and deployment
- Set up, install, and calibrate robots at customer sites
- Travel domestically and internationally to support installations and ongoing customer needs
- Work directly with customers to automate their specific tasks and workflows
- Diagnose and troubleshoot hardware and setup issues in the field, often without engineering on-site
- Relay clear, detailed feedback from the field back to the engineering team to drive product improvements
- Represent the company at tradeshows and customer-facing events
- Support data collection efforts (feeds ML models), both in the field and in-house

### Requirements (verbatim or close paraphrase)
- Comfortable and hands-on with physical robot setup, installation, and calibration
- Willing and able to travel frequently, domestically and internationally
- Strong communicator; translate field observations into actionable feedback for engineers
- Comfortable being customer-facing (tradeshows, on-site visits)
- High ownership and adaptability; figure things out without a fixed playbook
- In-person in Seattle on weekdays when not traveling
- (No degree / years-of-experience requirement stated)

### Preferred / bonus skills
- Prior experience installing, maintaining, or servicing robots or industrial equipment in the field
- Experience working directly with customers in manufacturing or industrial settings
- Basic troubleshooting of sensors, actuators, or embedded systems
- Experience supporting data collection for robotics or ML applications
- Valid passport

### Standards or certifications mentioned
None

---

## Posting 2
**Source:** Indeed
**Location:** Redmond, WA
**Role title:** Robot Technician (Day Shift)
**Company:** Sigma Design
**Date seen:** 2026-12-08
**URL:** https://www.indeed.com/viewjob?jk=c28647674616885b
**WA state:** yes

### Responsibilities (verbatim or close paraphrase)
- On-site maintenance, troubleshooting, and repair of robotic systems; diagnose mechanical, electrical, and control-system faults and restore equipment with minimal downtime
- Perform preventive and corrective maintenance on robotic systems and associated mechanical, electrical, and control-system components
- Troubleshoot mechanical, electrical, software, and controls-related issues to identify root causes
- Execute repairs, adjustments, component replacements, and routine checks per procedures and technical documentation
- Establish, document, and refine SOPs, maintenance procedures, and troubleshooting workflows
- Serve as technical point of contact for robotic systems in the field; provide operational guidance to site personnel
- Ensure adherence to maintenance, safety, and operational procedures
- Collaborate with engineering, data, and technical teams; communicate field findings and support system improvements
- Provide feedback on equipment performance, reliability, and design/process improvements
- Assist with installation, setup, commissioning, shutdown, and relocation
- Maintain records of maintenance, repairs, and recurring issues
- Support safe operation of robotic systems; follow safety procedures

### Requirements (verbatim or close paraphrase)
- High school diploma or equivalent (associate degree in robotics, automation, electronics, mechatronics preferred)
- Minimum 2 years troubleshooting, maintaining, repairing, or operating complex mechanical, electrical, robotic, or automated systems
- Structured, methodical troubleshooting of mechanical and electrical systems
- Working knowledge of mechanical systems, electrical systems, sensors, actuators, motors, and/or industrial controls
- Use of diagnostic tools, test equipment, technical documentation, schematics, wiring diagrams
- Ability to create, refine, and follow procedural and maintenance documentation
- Strong written/verbal communication; teamwork with engineers, technicians, site personnel
- Work independently in the field and escalate appropriately
- PPE; lift up to 50 lb; stand up to 12 hours

### Preferred / bonus skills
- Experience with robotics, automation, electromechanical systems
- Linux (basic diagnostics, command line, running scripts)
- Basic coding/scripting, particularly Python

### Standards or certifications mentioned
None named (general safety procedures, PPE)

---

## Posting 3
**Source:** Indeed
**Location:** Seattle, WA
**Role title:** Robotics Engineer I
**Company:** Blue Origin
**Date seen:** 2026-12-08
**URL:** https://www.indeed.com/viewjob?jk=2d6d4ba95184a23d
**WA state:** yes

### Responsibilities (verbatim or close paraphrase)
- Develop, train, fine-tune, and evaluate robot manipulation policies (vision-language-action models, imitation learning, reinforcement learning) on multi-step tasks
- Collect teleoperation demonstration data; build data pipelines for policy training and benchmarking
- Build and maintain simulation environments in NVIDIA Omniverse, Isaac Sim, Isaac Lab; work to close the sim-to-real gap
- Integrate, bring up, and operate robot hardware: arms, dexterous hands and grippers, cameras, force/torque sensors, commercial platforms
- Write and maintain robot software in ROS 2, including control interfaces, perception pipelines, and safety limits on joints, forces, and workspace
- Support system-level trade studies (mobility, power, thermal, compute, comms) via analyses, simulations, prototype tests
- Document results clearly and share findings with team and stakeholders

### Requirements (verbatim or close paraphrase)
- B.S. in Robotics, ME, EE, CS, Aerospace, or related
- Hands-on experience with real robot hardware via coursework, research, internships, or project teams
- Proficiency in Python; working knowledge of C++
- Familiarity with robot kinematics, dynamics, and control fundamentals
- Experience with at least one robotics simulation environment
- Comfort working in a lab: assembling hardware, wiring, debugging sensors, safely operating robots
- U.S. person (export control)

### Preferred / bonus skills
- M.S. or equivalent research experience
- Training/fine-tuning learned robot policies (IL, RL, VLA/foundation models) with PyTorch or JAX
- ROS 2
- NVIDIA Omniverse / Isaac Sim / Isaac Lab
- **Experience with industrial or collaborative robot arms (e.g., Universal Robots)**
- Physics-based terrain/contact modeling
- Computer vision for manipulation (pose estimation, segmentation, depth sensing)
- Teleoperation systems / data collection for robot learning
- Hardware for harsh environments

### Standards or certifications mentioned
None (export control / ITAR-style U.S. person requirement)

---

## Posting 4
**Source:** Indeed
**Location:** Sedro-Woolley, WA (hybrid)
**Role title:** Robotics AI Engineer - Robot Learning
**Company:** Janicki Industries
**Date seen:** 2026-12-08
**URL:** https://www.indeed.com/viewjob?jk=feed353bcb794140
**WA state:** yes

Context: Robotics for high-mix, low-volume aerospace/defense manufacturing (new automated plant in Montana: robotic material loading, automated CMMs, finishing); robots that "work alongside sophisticated manufacturing equipment."

### Responsibilities (verbatim or close paraphrase)
- Robot learning: develop and train neural networks that translate visual information and human demonstrations into robot actions (imitation learning, RL, robot foundation models)
- VLA models: build training pipelines from camera data and human teleoperation; adapt approaches incl. NVIDIA Isaac GR00T for manipulation skills
- Simulation: use Isaac Sim, Isaac Lab, Omniverse to create environments, generate training data, train/evaluate behaviors before deploying to hardware
- Computer vision: perception systems for object recognition and scene understanding (YOLO, segmentation, depth sensing)
- Real-world deployment: work with robotics, mechanical, electrical engineers to bring trained models onto machines, evaluate and improve

### Requirements (verbatim or close paraphrase)
- Bachelor's in ME, CS, or closely related field from an ABET-accredited program (required)
- Strong foundation in ML, software engineering, or robotics, with hands-on experience in at least one of: robotics simulation (Isaac Sim/Lab, Omniverse); neural networks for manipulation/IL/RL/learning from demonstration; computer vision (detection, segmentation, YOLO); AI model development in Python/PyTorch

### Preferred / bonus skills
- 2+ years engineering experience spanning robotics and AI
- Vision-language-action models, teleoperation-based training, NVIDIA Isaac GR00T

### Standards or certifications mentioned
ABET-accredited degree (explicitly required)

---

## Posting 5
**Source:** Indeed
**Location:** Centralia, WA
**Role title:** Travel Automation Robotics Technician II / III (internally: Hardware Technician II/III)
**Company:** Emtech, LLC (robotics & automation integrator)
**Date seen:** 2026-12-08
**URL:** https://www.indeed.com/viewjob?jk=1b1d75bb34075cc9
**WA state:** yes

### Responsibilities (verbatim or close paraphrase)
- Execute complex hardware projects in automation/robotics; apply mechanical principles to troubleshoot, assemble, optimize systems
- Manage hardware tasks incl. troubleshooting, retrofitting, systems, and supporting **work-cell bring-up**
- Lead small teams on automation/robotics projects; ensure high-quality assembly and adherence to project specs
- Extensive travel (up to 100%), domestic and international
- Proficiency in safety protocols; work in controlled environments
- Quality and precision in assembly and troubleshooting
- Communicate and collaborate in multidisciplinary teams; adapt to changing priorities

### Requirements (verbatim or close paraphrase)
- High school diploma or GED
- Minimum 1 year hands-on mechanical experience
- Comprehensive understanding of general electrical systems, mechanics, electronics, connectors, and cable assembly
- Strong technical proficiency in hardware, electrical systems, mechanical principles
- Proficiency in safety protocols; experience in controlled environments
- Valid driver's license; travel up to 100%

### Preferred / bonus skills
- Experience in robotics (highly desirable)
- ASE-certified mechanics encouraged

### Standards or certifications mentioned
ASE certification (preferred); general safety protocols

---

### Query: q=cobot, l=Washington State (~100 results; mix of controls/automation engineering, machining, and a company literally named "Cobot")

## Posting 6
**Source:** Indeed
**Location:** Richland, WA
**Role title:** Controls Engineer (all levels)
**Company:** G6 Engineering
**Date seen:** 2026-12-08
**URL:** https://www.indeed.com/viewjob?jk=82728c4d1db48066
**WA state:** yes

### Responsibilities (verbatim or close paraphrase)
- Design, programming, and implementation of automated control systems for industrial/manufacturing/food-processing clients
- Assist in designing and drafting electrical schematics, wiring diagrams, and control panel layouts
- Develop and test PLC and HMI programs under guidance of senior engineers
- Contribute to BOMs and I/O lists; basic system configuration and documentation
- Participate in assembly, testing, and commissioning of automation systems
- Troubleshoot and refine systems during deployment
- Prepare and maintain project documentation and manuals
- On-site support (travel <25%)

### Requirements (verbatim or close paraphrase)
- Bachelor's in Electrical Engineering, Control Systems, or related
- Basic understanding of PLC, HMI, SCADA (Allen-Bradley, Siemens, Ignition)
- Exposure to AutoCAD Electrical or similar
- Strong communication; cross-functional teamwork
- Occasional travel for installs/client meetings

### Preferred / bonus skills
- Internship or project experience in controls/automation
- Control hardware: sensors, relays, VFDs, motor starters, **safety devices**
- Basic electrical troubleshooting
- Familiarity with NFPA 70E, UL508A, or other relevant standards

### Standards or certifications mentioned
NFPA 70E, UL 508A

---

## Posting 7
**Source:** Indeed
**Location:** Seattle, WA (also Cupertino CA, Austin/Houston TX)
**Role title:** Automation Process Engineer, Manufacturing Automation Design & Engineering
**Company:** Amazon Data Services, Inc. (AWS Hardware Engineering)
**Date seen:** 2026-12-08
**URL:** https://www.indeed.com/viewjob?jk=409bd62476fa4a92
**WA state:** yes

Context: Team "designs, validates, and deploys automation solutions, including robotics, **cobots**, vision inspection, AI-powered quality systems, and automated assembly workflows" at contract manufacturer sites worldwide.

### Responsibilities (verbatim or close paraphrase)
- Own automation process specifications for server platform (Graviton) assembly
- Define automated assembly sequences and station allocations
- Specify robotic cell requirements
- Develop and execute process validation protocols for automated stations
- Drive automation deployment and ramp at contract manufacturer sites (25-30% travel)
- Identify automation opportunities; drive business case development
- Coordinate with central specialists to apply robotic, vision, and controls solutions
- Own automation KPIs: throughput, quality yield, automation rate, cycle time
- Influence product design for automated-assembly compatibility (DFM/DFA); participate in design reviews
- Define quality verification requirements, validate process capability
- Automation point of contact during New Product Introduction (NPI)

### Requirements (verbatim or close paraphrase)
- BS/MS in Mechanical, Manufacturing, or Industrial Engineering or equivalent
- 7+ years manufacturing process engineering in automated assembly environments
- Process specifications for electronic or precision hardware assembly
- Process validation methodologies (PFMEA, capability studies, DOE)
- Track record deploying automation in production
- Multi-site manufacturing experience
- Automation readiness during NPI from concept through ramp
- Leading design reviews; DFM/DFA feedback

### Preferred / bonus skills
- Custom silicon / ARM / server hardware assembly
- **Knowledge of robotic assembly systems and collaborative robots**
- Design-for-automated-assembly (DFAA)
- Electronics/server/data-center manufacturing
- Process optimization and cycle-time reduction
- Lean Six Sigma (Green Belt or higher)
- Cross-functional leadership; NPI lead experience

### Standards or certifications mentioned
Lean Six Sigma Green Belt (preferred); PFMEA / DOE / capability studies (methods)

---

## Posting 8
**Source:** Indeed
**Location:** Spanaway, WA
**Role title:** Senior Mechatronics & Robotics Technician, RME
**Company:** Amazon.com Services LLC (Reliability Maintenance & Engineering)
**Date seen:** 2026-12-08
**URL:** https://www.indeed.com/viewjob?jk=855d55a4aa4f1d1b
**WA state:** yes

### Responsibilities (verbatim or close paraphrase)
- Lead service technicians in installation and repair of automated packaging and distribution equipment; maintain robotics and material handling equipment (MHE)
- Design solutions for difficult problems and manage projects
- Train and mentor service and contract technicians; develop training plans
- Follow all safety procedures; promote safe working environment
- Maintain and troubleshoot conveyor systems
- Lead and audit preventive maintenance procedures
- Install, maintain, troubleshoot relay logic, ladder diagrams, control components, photo-eyes, motor starters, limit switches, proximity sensors, solenoids
- Create/close work orders (labor hours, maintenance, parts)
- Develop work plans for emergency repair of critical assets
- Lift up to 49 lb; shifts up to 12 hours

### Requirements (verbatim or close paraphrase)
- High school diploma or equivalent
- 1+ yr Microsoft Office
- Flexible schedule (weekends, nights, holidays)
- 4+ yrs predictive and preventive maintenance
- 4+ yrs repairing MHE, automated conveyors, or mechanical/controls equipment
- 4+ yrs reading blueprints and electrical schematics
- 4+ yrs demonstrating safety standards
- 3+ yrs troubleshooting/diagnostics of MHE

### Preferred / bonus skills
- Associate's or higher (mechanical or electrical focus)
- 2+ yrs apprenticeship in mechanical/electrical field
- Coordinating maintenance with multiple stakeholders (Operations, Safety)
- 4+ yrs electrical and electronic principles
- 2+ yrs PLC-based control systems
- **2+ yrs robotic operation and maintenance**

### Standards or certifications mentioned
None named (safety standards in general)

---

## Posting 9
**Source:** Indeed
**Location:** Sedro-Woolley, WA (travel to Montana)
**Role title:** Software Engineer - Factory Automation
**Company:** Janicki Industries
**Date seen:** 2026-12-08
**URL:** https://www.indeed.com/viewjob?jk=ce7e88ae7ff4dc9c
**WA state:** yes

Context: New machining facility with ~25 five-axis mills; "Pallets, billets, tools, chips, and finished parts will move under machine control via AGVs, AMRs, robots, and **cobots**." Role writes the orchestration software.

### Responsibilities (verbatim or close paraphrase)
- Coordinate AGV/AMR pallet shuttling, chip evacuation, cutter delivery
- Enable robotic billet handling, clamping, and work preparation
- Build scheduling/sequencing engine targeting zero spindle wait
- Traffic management, zone control, deadlock detection and recovery
- Look-ahead material and tooling staging
- Coordinate mixed-vendor fleets and protocols on shared bidirectional lanes
- Integration services for SAP, tool life, machine state, program status, MES
- Simulation and digital-twin tooling for safe, high-volume testing
- Operator interfaces for visibility, override, and explanation
- Robust exception handling as a core capability
- Direct AI coding agents; spec-first development; rigorous verification of AI-generated code

### Requirements (verbatim or close paraphrase)
- 5+ years building production systems that run unattended with real failure consequences
- Bachelor's in EE, Software Eng, Computer Eng, or related (Master's preferred)
- Distributed systems fundamentals: event-driven design, idempotency, state reconciliation, partial failure, back-pressure
- Shipping scheduling, planning, or optimization systems
- Fluency in Python, C#, Java, Go, or Rust
- Testing, CI, observability, simulation-first development
- Travel to MT and WA; time on the factory floor
- US Citizen / LPR (ITAR/EAR)

### Preferred / bonus skills
- Master's degree

### Standards or certifications mentioned
ITAR / EAR (export control)

---

## Posting 10
**Source:** Indeed
**Location:** Seattle, WA (also Sunnyvale CA, Austin/Houston TX)
**Role title:** Automation Controls Engineer, Manufacturing Automation Design & Engineering
**Company:** Amazon Data Services, Inc. (AWS Hardware Engineering)
**Date seen:** 2026-12-08
**URL:** https://www.indeed.com/viewjob?jk=8b0a5801c7321e1f
**WA state:** yes

Context: Same team as Posting 7 (deploys "robotics, **cobots**, vision inspection, AI-powered quality systems"). Role is the controls/electrical architect that "connects every robot, sensor, actuator, and inspection system."

### Responsibilities (verbatim or close paraphrase)
- Define controls architecture: PLC programming standards, HMI frameworks, safety system design, network topology
- Design and program PLC-based control systems for automated assembly lines
- Develop standardized HMI interfaces for operators and production monitoring
- Architect industrial networks (EtherNet/IP, PROFINET, EtherCAT)
- Design safety system architecture per **ISO 13849** and **IEC 62443** (functional safety and cybersecurity)
- Create reusable control templates and code libraries for global deployment
- Define MES integration specs and data exchange protocols between cells and enterprise systems
- Lead controls architecture reviews for in-house and vendor-supplied systems
- 25-30% travel to contract manufacturers

### Requirements (verbatim or close paraphrase)
- Bachelor's in EE, Controls, Computer Eng, or equivalent
- 7+ years designing industrial control systems for automated manufacturing
- PLC programming (Siemens TIA Portal, Allen-Bradley Studio 5000, Beckhoff TwinCAT)
- Industrial safety system design (ISO 13849, safety PLCs, safety networks)
- Industrial network protocols (EtherNet/IP, PROFINET, EtherCAT, OPC-UA)
- Defining control system standards for multi-site deployment

### Preferred / bonus skills
- MES integration and manufacturing data exchange
- HMI/SCADA (Ignition, WinCC, FactoryTalk)
- Industrial cybersecurity (IEC 62443)
- Servo motion control and multi-axis coordination
- Electronics/server/precision manufacturing
- Leading controls design reviews of third-party automation
- Lean Six Sigma Green Belt+

### Standards or certifications mentioned
ISO 13849, IEC 62443, OPC-UA (protocol), Lean Six Sigma Green Belt

---

### Query: q=UR5+robot, l=Washington State — **0 results**

### Query: q=UR10+robot, l=Washington State — **0 results**

### Query: q="Universal Robots", l=Washington State — **4 results** (Blue Origin x3, Accenture x1); Posting 3 re-surfaced here

## Posting 11
**Source:** Indeed
**Location:** Seattle, WA
**Role title:** Process Development Engineer II (entry-level)
**Company:** Blue Origin (Operations)
**Date seen:** 2026-12-08
**URL:** https://www.indeed.com/viewjob?jk=3130c291f5c81d49
**WA state:** yes

### Responsibilities (verbatim or close paraphrase)
- Design, develop, prototype, and qualify automated manufacturing processes (welding, inspection, machining, additive) for launch vehicle hardware
- Build industrial robot-based process-qualification cells
- Design and execute Design of Experiments on production alloys; define operating windows and lock production parameters
- Drive first-article proofs and low-rate initial production; author qualification packages (AWS/ASME welding, ASTM/AMS NDT)
- **Build and commission automated cells**: weld robots, inspection robots, robot-tended CNC and laser cells; design/specify end-effectors, fixturing, workholding; **program robots** and CNC motion; **integrate machine vision and force sensing**
- Author requirements, process specs, DoE reports, qualification packages, work instructions
- Represent automation/process perspective at design gated reviews
- Root-cause investigation of failed welds/inspections; drive corrective action
- Follow and enforce safety, quality, regulatory standards

### Requirements (verbatim or close paraphrase)
- B.S. in ME, Materials, Manufacturing, Welding Eng, Robotics, Mechatronics, or related
- 0-2 years experience (internships, co-ops, academic/project work count) in process development, manufacturing eng, CNC, or automation/robotics
- Hands-on build experience (lab, shop, maker space, competition team, research, internship)
- 3D CAD (CATIA, NX, SolidWorks)
- Foundational knowledge: welding, NDI, CNC, additive, assembly; at least one alloy family
- Foundational DoE, statistics, process capability (Cp/Cpk)
- **Exposure to industrial automation, robotics, or CNC through coursework, projects, or internships**
- Interpret engineering drawings, GD&T, industry standards
- Strong written/verbal communication
- U.S. export control eligibility

### Preferred / bonus skills
- Internship/co-op in process development; hands-on welding, CNC, NDI, coatings, heat treat
- DoE/statistics tools (Minitab, JMP, Python/R)
- CNC operation/programming, G-code, CAM; fixturing design
- Robotics coursework or projects (capstone, research lab)
- **Robot programming exposure (FANUC, KUKA, Universal Robots, ABB, ROS)**
- Machine vision (Cognex, Keyence, OpenCV) / sensor integration
- PLCs (Allen-Bradley, Siemens), HMIs, EtherCAT/Profinet/EtherNet/IP
- Programming: Python, C++, MATLAB, G-code, ladder logic
- Maker history, competition teams, undergraduate research, capstone

### Standards or certifications mentioned
AWS / ASME (welding qualification), ASTM / AMS (NDT), GD&T; export control

---

## Posting 12
**Source:** Indeed
**Location:** Redmond, WA (up to 75% travel)
**Role title:** Robotics Automation Engineer / Senior Engineer
**Company:** Accenture
**Date seen:** 2026-12-08
**URL:** https://www.indeed.com/viewjob?jk=5955a98793bca797
**WA state:** yes

### Responsibilities (verbatim or close paraphrase)
- Design, program, configure, and deploy industrial robots, **collaborative robots**, AMRs/AGVs, mobile manipulation
- Integrate robots with end effectors, conveyors, **safety systems**, machine vision, sensors, PLCs, SCADA, MES, WMS, ERP
- Develop robot programs, control logic, interfaces using OEM tools, ROS/ROS 2, Python, C++
- Support cell design, **reach and cycle-time studies**, tooling specs, layout validation, **safety assessment**, equipment selection
- Use digital twins and simulation for offline programming, layout validation, virtual commissioning, fleet sizing
- Support perception, localization, SLAM, motion planning, task planning, sensor fusion
- Contribute to robot training/validation (synthetic data, sim-to-real)
- Integrate fleets with orchestration platforms (task allocation, traffic, exception handling)
- Conduct integration, safety, HIL, **FAT, SAT**, and production-readiness testing
- Troubleshoot software, controls, network, sensor, mechanical issues through commissioning and post-go-live
- Document programs, interfaces, configurations, test evidence, SOPs, runbooks

### Requirements (verbatim or close paraphrase)
- 3+ years in robotics automation, robot programming, controls integration, AMR/AGV, or autonomous systems
- **Hands-on with at least one industrial robot, cobot, or mobile-robot ecosystem (FANUC, ABB, KUKA, Universal Robots, or equivalent)**
- Robotics fundamentals: coordinate frames, kinematics, motion, sensors, controls, **safe operation**
- Integrating robotics with automation equipment, software, processes
- Read engineering drawings; troubleshoot across hardware/software; work safely
- Awareness of "Physical AI" lifecycle (simulation, training, orchestration, industrial data)
- Bachelor's or equivalent experience

### Preferred / bonus skills
- AMR/AGV fleet management, multi-vendor orchestration
- ROS/ROS 2, Python, C++, machine vision, SLAM, sensor fusion, motion planning
- Isaac Sim, Isaac ROS, Omniverse, Gazebo, Visual Components, Siemens Tecnomatix, DELMIA
- Robot learning, synthetic data, RL/IL, sim-to-real
- PLC/SCADA, OPC UA, MQTT, MES, WMS, ERP, cloud/edge
- **Functional-safety standards, safeguarding, risk assessment**, cybersecurity

### Standards or certifications mentioned
"Functional-safety standards" and risk assessment (generic, no specific standard named); OPC UA, MQTT (protocols)

---

## Posting 13
**Source:** Indeed
**Location:** Seattle, WA
**Role title:** Build Engineer III
**Company:** Blue Origin (Operations)
**Date seen:** 2026-12-08
**URL:** https://www.indeed.com/viewjob?jk=eb12d906683bfe7b
**WA state:** yes

### Responsibilities (verbatim or close paraphrase)
- Build, integrate, and commission automated process cells, prototypes, and custom equipment for welding, inspection, machining, additive (mechanical assembly, wiring, pneumatics, sensor/process-equipment installation)
- **Program and commission cell controls, including industrial robots and cobots**, PLCs and HMIs, motion, machine vision, process sensors; develop and debug control logic
- Contribute to cell/equipment design; design/modify fixtures, **end-effectors**, brackets
- Real-time problem solving with design and fabrication teams during build
- Run process qualification builds (DoE, coupons, first articles, capability studies); capture qualification data
- Plan and facilitate build/integration with Production Ops, Supply Chain, Facilities, EHS, Quality, integrators, **robot OEMs**, vendors
- Technical support on cell functional, process, and safety requirements; **verify safeguarding, interlocks, and safety functions before a cell runs**
- Troubleshoot cells; root cause and corrective action into hardware, controls, process
- Guide technicians through build, debug, sustainment
- Manage schedules and budgets; multiple concurrent projects
- Ensure compliance with safety, quality, regulatory standards

### Requirements (verbatim or close paraphrase)
- Bachelor's in Mechanical, Electrical, Mechatronics, Manufacturing, Robotics, or Controls Engineering
- 4+ years hands-on building, integrating, or commissioning automated equipment, robotic cells, custom machines
- Automation build/integration methods: mechanical assembly, electrical wiring and panel integration, pneumatics, sensor/actuator integration, lifting and rigging, commissioning
- **Programming and commissioning industrial robots (FANUC, KUKA, ABB, Universal Robots, or similar)** and PLC/HMI (Rockwell, Siemens, Beckhoff)
- Supporting process development/qualification on automated equipment (DoE, first articles, capability studies)
- Managing multi-discipline projects and system-level integration
- CAD (Creo, CATIA, NX) for fixtures/brackets
- ASME Y14.5 drafting standards; read electrical schematics

### Preferred / bonus skills
- Rapid prototyping, DFM, DFA
- Materials, GD&T, tolerance stack-up
- **Familiarity with ISO 10218, ISO/TS 15066, ISO 13849, NFPA 79**, AWS D17.1, ASME BTH-1
- Custom machine design (motors, actuators, linear rails, pneumatics, hydraulics, bearings)
- Automated welding or automated inspection cells (robot/gantry ultrasonic, eddy current)
- Machine vision, **force-torque sensing**, seam tracking, **offline robot programming and simulation (RoboDK, Process Simulate)**
- PLC: Studio 5000, TIA Portal, TwinCAT; panel design (EPLAN, AutoCAD Electrical)
- Python for test automation and data capture
- Windchill / Teamcenter PLM
- Hands-on builds outside work (robotics, CNC, competition teams)

### Standards or certifications mentioned
**ISO 10218, ISO/TS 15066**, ISO 13849, NFPA 79, AWS D17.1, ASME BTH-1, ASME Y14.5

---

### Query: q="human-robot collaboration" engineer, l=Washington State — ~400 results but **essentially all noise** (IT, cloud, analytics, structural roles; quotes not honored). No relevant postings collected; Controls Engineer (Posting 6) re-surfaced.

---

## Search Batch 2 — LinkedIn Jobs, Washington State (geoId 103977389)

Note: LinkedIn search works logged-out (guest view) but keyword matching is very loose ("collaborative robot" → 4,000+ results; "cobot engineer" → 9,000+; "UR5 automation" → 4,000+; "Universal Robots" engineer → 3,000+), dominated by Physical-AI/autonomy/software roles. Individual job pages load for guests but LinkedIn throws an auth wall after ~2 views. Plain `location=Washington State` resolved to Washington, DC — used geoId instead.

### Query: keywords=collaborative robot — top WA results mostly autonomy/agtech/business roles (TerraClear Sr Robotics Engineer — ag rover autonomy, reviewed but not collected as off-target for cobots)

### Query: keywords=UR5 automation — results are general automation/controls roles (no UR5-specific mention in titles)

## Posting 14
**Source:** LinkedIn
**Location:** Seattle, WA
**Role title:** Staff Manufacturing Engineer, Automation Equipment
**Company:** Shield AI
**Date seen:** 2026-12-08
**URL:** https://www.linkedin.com/jobs/view/4491095849
**WA state:** yes

### Responsibilities (verbatim or close paraphrase)
- Lead design and implementation of production automation equipment: process definition, analytical sizing, concept, detailed design, integration, FAT, installation, SAT, ramp, handoff
- Analytical models for takt time, cycle time, OEE, capacity, buffers, labor, reliability
- Research and qualify advanced automation technologies (manufacturability, capability, throughput, safety, maintainability)
- Design automation cells, tooling, fixtures, **robot end effectors**, motion systems, material handling, **guarding**, service access
- Write RFQs, equipment/functional specs, interface requirements, verification plans, FAT/SAT protocols
- Define integrated mechanical, electrical, controls, robot, vision, servo-motion, recipe, traceability, fault-recovery, and Digital Factory interface requirements
- Own projects through design reviews, risk mitigation, build, debug, commissioning, ramp
- PFMEA, control plans, MSA, capability studies, fault-recovery testing, rate demonstrations
- Troubleshoot equipment/process failures; improve quality, availability, MTBF, MTTR

### Requirements (verbatim or close paraphrase)
- Bachelor's in Mechanical, Manufacturing, Mechatronics, or related
- 10+ years designing, integrating, or commissioning industrial automation equipment
- Mechanical design: machinery, tooling, fixtures, GD&T, tolerance analysis, servo mechanisms, pneumatics, hydraulics, guarding, **machine safety**
- Siemens PLCs/HMIs, **FANUC robots**, PROFINET and PROFIsafe, machine vision, servo systems, manufacturing data interfaces
- CAD: Siemens NX, SolidWorks, AutoCAD; review electrical/controls documentation
- Leading system integrators and complex automation projects (scope, schedule, risk, suppliers)
- **Working knowledge of applicable OSHA, NFPA, UL, ANSI, and ISO standards**

### Preferred / bonus skills
- Automated electromechanical assembly, servo-press, calibration, functional/endurance test systems
- Automated cutting, forming, welding, cleaning, leak/pressure test
- Robotic coating, dispensing, cure control, inspection
- Automated drilling, fastening, sealant dispensing, metrology, large-assembly handling
- Digital Factory interfaces, serialized genealogy, equipment data integration

### Standards or certifications mentioned
OSHA, NFPA, UL, ANSI, ISO (generic); PROFIsafe (safety protocol)

---

## Search Batch 3 — National (WA yielded 14 postings, < 15 threshold)

### Query: Indeed q="Universal Robots", no location (~200 results; strongly on-target — integrators, Teradyne/UR, aerospace/defense manufacturing)

## Posting 15
**Source:** Indeed
**Location:** Livonia, MI
**Role title:** Robot Programmer – Palletizing Automation (FANUC / PalletPRO)
**Company:** Neuromech Systems (controls & automation integrator, automotive OEM/Tier 1)
**Date seen:** 2026-12-08
**URL:** https://www.indeed.com/viewjob?jk=544999191532e8da
**WA state:** no

### Responsibilities (verbatim or close paraphrase)
- **Program, configure, and troubleshoot collaborative robots (cobots)** for palletizing, pick-and-place, and material handling
- Learn and use FANUC PalletPRO to configure and optimize robotic palletizing
- Develop/modify robot motion sequences, palletizing patterns, application logic
- Integrate cobots with PLCs, sensors, end-of-arm tooling, other automation equipment
- Robotic cell setup, testing, commissioning, production startup at customer sites
- Troubleshoot robot programming, communication, electrical, mechanical issues
- Collaborate with controls engineers on I/O mapping, **safety systems**, robot-to-PLC communication
- Maintain robot programs, system documentation, commissioning reports
- Travel to customer sites

### Requirements (verbatim or close paraphrase)
- Basic knowledge or hands-on experience in robotics, automation, mechatronics, or controls
- Fundamental robot programming concepts: motion control, **coordinate systems**, robot operation
- Industrial automation components: sensors, actuators, PLCs, I/O
- Read technical documentation, electrical schematics, mechanical drawings
- Problem-solving and troubleshooting
- Willingness to learn FANUC cobot programming and PalletPRO
- Work in hands-on industrial environments

### Preferred / bonus skills
- **Programming collaborative robots: FANUC CRX, Universal Robots (UR), ABB GoFa, KUKA LBR, Doosan**
- FANUC teach pendant, ROBOGUIDE, PalletPRO
- Palletizing, pick-and-place, packaging, material handling
- **Robot motion planning, TCP configuration, coordinate frames, payload settings**
- End-of-arm tooling, vacuum grippers
- Allen-Bradley / Siemens PLCs; EtherNet/IP, PROFINET
- **Collaborative robot safety principles, risk assessments, applicable safety standards**
- Commissioning, troubleshooting, production support
- Associate's or Bachelor's in Robotics, EE, ME, Mechatronics, or equivalent

### Standards or certifications mentioned
"Applicable safety standards" for cobots + risk assessment (no specific standard named); PPE / customer safety requirements

---

## Posting 16
**Source:** Indeed
**Location:** Grand Prairie, TX
**Role title:** Manufacturing Robotics Engineer - E2
**Company:** Lockheed Martin (Missiles and Fire Control, Advanced Manufacturing Technology)
**Date seen:** 2026-12-08
**URL:** https://www.indeed.com/viewjob?jk=f8ad5a1c5d22850d
**WA state:** no

### Responsibilities (verbatim or close paraphrase)
- Improve manufacturing via automation, robotics, process improvement; develop and deploy solutions for throughput, quality, safety
- Solutions include **industrial robots, collaborative robots**, vision systems, AI-enabled motion planning, smart manufacturing cells
- Assess manufacturing needs, define requirements, evaluate technology options
- Full automation lifecycle: feasibility studies, automation assessments, system design, integration, testing, pilot, production deployment
- Design/configure components; **program robots and controls**; integrate sensing, tooling, mechanical equipment; troubleshoot; verify performance against requirements
- Apply engineering methods and **safety practices**; document results
- Technical documentation, **operator training**, maintenance readiness, transition to production
- Contribute to design reviews, automation standards, reusable solutions
- Prepare scope, cost estimates, schedules; track and communicate risks
- Coordinate with suppliers and **robotic system integrators** on requirements, integration, testing, acceptance

### Requirements (verbatim or close paraphrase)
- Bachelor's in Robotics, ME, EE, Manufacturing Eng, or related (or equivalent experience)
- Experience applying robotics/automation via work, internships, or hands-on projects
- Working knowledge of robot programming, PLCs, or controls integration
- Engineering design, system integration, testing, troubleshooting of electromechanical systems
- Interpret requirements, document work, collaborate in multidisciplinary teams

### Preferred / bonus skills
- **Hands-on with industrial or collaborative robots (FANUC, ABB, KUKA, Universal Robots)**
- Allen-Bradley / Siemens PLCs, HMIs, industrial networks
- Machine vision, sensors, end-of-arm tooling, automated material handling
- Robotic simulation, offline programming, CAD, Python or C++
- Manufacturing processes and **robotic safety practices**; equipment deployment, operator training

### Standards or certifications mentioned
None specific ("robotic safety practices")

---

(Reviewed, not collected: Teradyne "Customer Production Support Engineer" — semiconductor ATE support; matched "Universal Robots" only via company boilerplate. Keyword-match false positive worth noting for synthesis.)

## Posting 17
**Source:** Indeed
**Location:** United States (remote/field; 30-50% travel)
**Role title:** Application Engineer
**Company:** Augmentus (robot offline-programming software platform)
**Date seen:** 2026-12-08
**URL:** https://www.indeed.com/viewjob?jk=1f0ec39e1fa14539
**WA state:** no

### Responsibilities (verbatim or close paraphrase)
- Program and deploy robotic systems for surface treatment, painting, welding, etc., using the Augmentus platform and traditional OEM programming environments
- **Develop and validate robot programs using offline programming (OLP) tools** before site deployment
- Configure and integrate robot hardware, end-of-arm tooling, sensors, PLCs, ancillary equipment into production-ready cells
- On-site commissioning, fine-tuning, handover (domestic and international)
- Troubleshoot mechanical, electrical, programming issues; document resolutions
- Pre-sales support: proof-of-concept testing, simulation demos, technical feasibility assessments
- Gather application requirements; define system configurations
- Technical documentation: work instructions, commissioning reports, user guides
- Post-deployment support and **training of end users and maintenance personnel**
- Feed field insights back to the product team

### Requirements (verbatim or close paraphrase)
- 3+ years hands-on programming, deploying, commissioning industrial robots (**FANUC, ABB, KUKA, Yaskawa, Universal Robots**) in manufacturing or integration
- Proficiency with at least one OLP tool (ROBOGUIDE, RobotStudio, KUKA.Sim, MotoSim, Delfoi, Robotmaster)
- Integrating robots with tooling, sensors, conveyors, PLCs, **safety systems**
- Troubleshoot robot mechanics, controller software, I/O, network comms
- EtherNet/IP, PROFINET, DeviceNet; basic ladder logic
- 30-50% travel
- Communicate with operators, maintenance, engineering staff

### Preferred / bonus skills
- Abrasive blasting, spray painting, thermal spray, arc/spot welding
- 3D scanning, point clouds, **vision-guided robotics**
- Robot simulation and virtual commissioning
- CAD (SolidWorks, AutoCAD) for cell layouts and fixtures
- Background at an integrator, robot OEM, or distributor
- Bachelor's or Associate's in Mechatronics, EET, Industrial Automation, ME (or 5+ yrs hands-on in lieu)

### Standards or certifications mentioned
None

---

## Posting 18
**Source:** Indeed
**Location:** Springfield, MO
**Role title:** Robotics & Automation Technician (entry-level)
**Company:** Creative Modular Construction
**Date seen:** 2026-12-08
**URL:** https://www.indeed.com/viewjob?jk=c3bddbf9b410082d
**WA state:** no

### Responsibilities (verbatim or close paraphrase)
- Assist installing, wiring, assembling, maintaining robotic systems and automated equipment
- Help test and start up new equipment
- Routine inspections, preventive maintenance, minor repairs
- Assist troubleshooting; identify improvements
- **Learn basic robot operation, programming concepts, and teach pendant use**
- Read and follow PLC ladder logic, wiring diagrams, schematics
- Maintain maintenance records
- Follow safety procedures incl. **lockout/tagout (LOTO)** and PPE

### Requirements (verbatim or close paraphrase)
- High school diploma or GED
- 0-2 years in manufacturing, electrical, maintenance, trades, or military
- General electrical knowledge; hand/power tools
- Read PLC ladder logic, wiring diagrams, schematics
- Multimeter and basic electrical troubleshooting
- Attention to detail; commitment to safety

### Preferred / bonus skills
- Technical training in robotics, mechatronics, electrical, industrial maintenance
- **Experience with FANUC, ABB, KUKA, Universal Robots**, Allen-Bradley, Siemens
- OSHA 10, forklift, aerial lift certification

### Standards or certifications mentioned
**OSHA 10** (preferred); LOTO

---

## Posting 19
**Source:** Indeed
**Location:** Florence, KY
**Role title:** Automation Engineer I
**Company:** Jabil Circuit
**Date seen:** 2026-12-08
**URL:** https://www.indeed.com/viewjob?jk=7d9ab7cb2811478b
**WA state:** no

### Responsibilities (verbatim or close paraphrase)
- Design, develop, test, support automation systems and machinery
- Develop/modify PLC, HMI, and motion control programs
- Support integration of industrial robots, vision systems, servo systems, peripheral equipment
- Create/maintain electrical schematics, control documentation, design specs
- Concept development and feasibility studies for new automation
- Integrate/troubleshoot machine vision (Keyence, Cognex)
- **Support robotic integration, programming, troubleshooting for FANUC and Universal Robots**
- Configure industrial networks (EtherNet/IP, EtherCAT, PROFINET)
- Motion control: servo drives, VFDs, motor control
- Commissioning, startup, validation, production support
- **Support safety system integration incl. Safety PLCs and machine safety devices per applicable standards**
- Root cause analysis and corrective action
- Continuous improvement: cycle time, reliability, process optimization
- Project planning, documentation, cost estimation
- Maintain PLC backups, network configs, operating procedures

### Requirements (verbatim or close paraphrase)
- Bachelor's in EE, Electronics, Mechatronics, Robotics Eng, or related
- 1-2 years in automation/controls/manufacturing automation
- PLC programming, HMI development, industrial controls
- Motion control (servo motors/drives, VFDs)
- Industrial robotics integration and programming concepts
- Industrial machine vision
- Industrial protocols: EtherNet/IP, EtherCAT, PROFINET, Modbus
- Electrical controls design, ladder logic, troubleshooting
- **Machine safety systems and safety control integration**
- Analytical/problem solving; cross-functional teamwork; documentation

### Preferred / bonus skills
- Basic exposure to PLC, HMI, robotics, or industrial automation (for early-career applicants)

### Standards or certifications mentioned
"Applicable standards and regulations" for machine safety (none named)

---

**Indeed blocked further searches at this point** ("Additional Verification Required" / Cloudflare bot check on q=cobot national). Not bypassed. Remaining national collection done via LinkedIn guest view.

### Query: LinkedIn keywords="Universal Robots" engineer, location=United States (10,000+; loose match)

(Reviewed, not collected: Universal Logistics Holdings "Warehouse Robotics Engineer", Warren MI — AMR/AGV/ASRS warehouse focus, matched on company name "Universal". Note: does list "functional safety requirements, risk assessment" for mobile robots.)

## Posting 20
**Source:** LinkedIn
**Location:** Sterling, VA
**Role title:** Robotics Engineer
**Company:** Molg (robotic electronics disassembly / circular manufacturing microfactories)
**Date seen:** 2026-12-08
**URL:** https://www.linkedin.com/jobs/view/4498520008
**WA state:** no

### Responsibilities (verbatim or close paraphrase)
- Deliver high-quality, testable code for integrated robotic hardware (microfactories)
- Build CAD-to-robot motion and grasp planning workflow software
- Develop simulation and motion planning capabilities
- Collaborate with mechanical, electrical, software engineers on tooling, fixturing, vision, control systems

### Requirements (verbatim or close paraphrase)
- 3+ years industry experience developing automated solutions with **6-DOF robots**
- 3+ years Python3 or C++
- ROS / ROS 2 or similar framework
- Linux, shell, git, containers, CI/CD, OOP
- **Core robotics principles: homogeneous transformations, forward and inverse kinematics, closed-loop control, path and motion planning, localization**
- Physical robots from industry-leading manufacturers (ABB, FANUC, KUKA)
- Taking robotics software from proof-of-concept to production (observability, error handling, graceful failure recovery)
- Integrating software with robot hardware, controllers, task planners; **validating on physical robots, not only in simulation**
- Diagnosing robot behavior from live-cell data, logs, telemetry (sim vs. hardware)
- Making software robust to real-world tolerances, compliance, part-to-part variability
- Strong communication; in-person

### Preferred / bonus skills
None listed separately

### Standards or certifications mentioned
None

---

### Query: LinkedIn keywords=cobot engineer, location=United States (11,000+; loose match — many AV/autonomy roles)

## Posting 21
**Source:** LinkedIn
**Location:** Glen Cove, NY (onsite 3+ days/wk)
**Role title:** Senior Robotics Control Systems Engineer
**Company:** Standard Bots (collaborative robot arm manufacturer)
**Date seen:** 2026-12-08
**URL:** https://www.linkedin.com/jobs/view/4450778093
**WA state:** no

### Responsibilities (verbatim or close paraphrase)
- Own control performance across robot products: smooth motion, tracking accuracy, **high-fidelity impedance control**
- Design and own control-loop benchmarking/validation: loop rates, sync jitter, tracking error across CAN and EtherCAT
- Analytically model actuator plants (motor → gearbox → feedback); verify through physical testing; set production tolerance bands
- **Implement and document safety-rated monitoring and stop functions to certification rigor**
- Maximize servo performance while maintaining stability, rejecting disturbances, suppressing vibration under dynamic loads
- Debug system-level issues spanning software, firmware, electrical, components
- Build test/diagnostic tooling for tuning, hardware characterization, fault injection
- Bridge hardware and software; mentor engineers

### Requirements (verbatim or close paraphrase)
- Strong classical controls: analytical and heuristic tuning, plant/controller modeling, gain and phase margin, bandwidth modeling and testing; real-time signal processing and filtering
- Cross-domain fluency: firmware, electrical, mechanical
- 5+ years modeling control systems, tuning loops on real systems, validating via physical experiments
- Strong written/verbal communication
- Tech stack: STM32, C/C++, MATLAB/Simulink, FreeRTOS, CAN, EtherCAT, Linux, CI/CD

### Preferred / bonus skills
- Modern control (MPC)
- Sensors (encoders), sensor fusion
- Interfacing with motion planning systems
- Board-level debugging (oscilloscopes, logic analyzers, DMMs)

### Standards or certifications mentioned
"Safety-rated monitoring and stop functions to certification rigor" (implies ISO 10218 / ISO 13849 functional safety; not named)

---

## Posting 22
**Source:** LinkedIn
**Location:** Detroit, MI
**Role title:** Robotics Engineer (Senior Level)
**Company:** Inbolt (3D vision robot guidance; robot-agnostic incl. Universal Robots)
**Date seen:** 2026-12-08
**URL:** https://www.linkedin.com/jobs/view/4490398592
**WA state:** no

### Responsibilities (verbatim or close paraphrase)
- Own the robot motion layer for vision-guided robots deployed on automotive lines (Stellantis, Toyota, Ford, GM, Bosch)
- **Dynamic, sensor-driven robot control**: close the loop between 3D vision and robot with low latency and deterministic behavior
- Motion planning for industrial arms: trajectory generation, path planning, collision avoidance, motion optimization
- One control abstraction across FANUC, ABB, KUKA, Yaskawa, Comau, **Universal Robots** and their programming languages
- Validate features on real robots in lab, then on customer lines
- Set code quality/testing standards; mentor; technical reference for application engineers and sales

### Requirements (verbatim or close paraphrase)
- 5+ years professional robotics experience owning complex features end to end
- Motion planning expertise for industrial arms
- Real-time static and dynamic robot control (closed loop, low-latency sensor-to-motion pipelines)
- Strong Python and/or C++; testing, code review, CI/CD
- Shipping robotics features to production with validation on real robots
- Abstractions across robot brands and languages
- **Foundations: kinematics, frames and transformations, integration with industrial or collaborative robot arms**
- Technical leadership; clear communication with engineers, sales, customers

### Preferred / bonus skills
- PhD in robotics (if production-focused)
- French language

### Standards or certifications mentioned
None ("safe to run in a factory")

---

## Posting 23
**Source:** LinkedIn
**Location:** Lorain, OH
**Role title:** Manufacturing / Robotics Engineer
**Company:** Camaco (automotive seating components)
**Date seen:** 2026-12-08
**URL:** https://www.linkedin.com/jobs/view/4450728992
**WA state:** no

### Responsibilities (verbatim or close paraphrase)
- Develop and implement cost-effective manufacturing processes per product specs and quality standards
- Time and method studies; lean / Kaizen support
- Engineering changes; launch coordination for new/revised products
- Plant layouts, work instructions, process flow, set-up procedures (safety, quality, productivity)
- **Handle automation with robotic materials and parts**
- Process FMEAs and process documentation
- Troubleshoot processes and equipment; refurbish/repurpose equipment
- Production measurables and incentive plans
- 8D problem resolution
- IATF 16949 documentation

### Requirements (verbatim or close paraphrase)
- Bachelor's in Manufacturing Engineering or related (or equivalent)
- 3+ years in automotive manufacturing
- **Robotic troubleshooting and programming; operate and program robotic weld cells**
- **Advanced knowledge of safety requirements**
- Allen-Bradley PLC programming/troubleshooting
- AutoCAD, blueprint reading, GD&T
- Six Sigma concepts; ERP/BOM setup
- Welding proficiency; fixture modification
- Root cause analysis to eliminate downtime
- **Test/change sensors, set up failsafes, adjust light curtains**, change feeders/powerpacks/reamers

### Preferred / bonus skills
None listed separately

### Standards or certifications mentioned
IATF 16949; PFMEA; 8D; Six Sigma

---

## Posting 24
**Source:** LinkedIn
**Location:** Alpena, MI (travel to customer sites)
**Role title:** Automation & Robotics Programmer
**Company:** Besser Company (concrete masonry machinery OEM)
**Date seen:** 2026-12-08
**URL:** https://www.linkedin.com/jobs/view/4482105919
**WA state:** no

### Responsibilities (verbatim or close paraphrase)
- Program and troubleshoot PLCs, HMIs, and FANUC robots (Studio 5000, FactoryTalk, **ROBOGUIDE**, Teach Pendant)
- Develop robot sequences, machine logic, **robotic simulations**
- Test, debug, commission equipment in-house and at customer sites; remote support
- Integrate automation into new equipment with ME/EE teams
- Technical documentation; continuous improvement
- Research new technologies

### Requirements (verbatim or close paraphrase)
- Degree in EE, Robotics Eng, or related preferred (or equivalent technical education + experience)
- 3 years industry experience
- PLC programming and industrial automation; Allen-Bradley PLCs, HMI, FANUC robots
- Read electrical schematics; troubleshoot automated machinery
- Problem solving; hands-on; multidisciplinary understanding
- Communication; willing to travel

### Preferred / bonus skills
- Knowledge of concrete products equipment / plant practices

### Standards or certifications mentioned
None

---

### Query: LinkedIn keywords=collaborative robot integration engineer, location=United States (10,000+)

(Reviewed, not collected: Genentech "Senior Principal Robotics Engineer - CVRM", Holly Springs NC — AMR/AGV/ASRS program lead for pharma greenfield; notes GMP, 21 CFR Part 11, safety fields. Off-target for cobot arms; very senior.)

## Posting 25
**Source:** LinkedIn
**Location:** Beverly, MA (up to 20% travel)
**Role title:** Principal Robotic Automation Engineer
**Company:** HighRes Biosolutions (laboratory automation)
**Date seen:** 2026-12-08
**URL:** https://www.linkedin.com/jobs/view/4484860800
**WA state:** no

### Responsibilities (verbatim or close paraphrase)
- Define deployment standards, integration patterns, acceptance criteria for commissioning lab automation systems
- Architect multi-system deployments integrating with LIMS, ELN, third-party software; cross-system workflow orchestration and sample tracking
- Integrate new HighRes products and third-party devices into deployment processes
- Define how new/uncommon products are operated, integrated, tested; evaluate platforms for deployment readiness
- Partner with Product, Applications, Software, System Design on NPI requirements
- Final technical escalation point for integration issues; root-cause patterns; systemic fixes
- Drive technical training programs, standards documentation, lessons learned
- Mentor engineers; represent automation engineering in design reviews

### Requirements (verbatim or close paraphrase)
- Bachelor's (CompE, CS, Robotics, BME, ME) + 8 yrs; or Master's + 7; or Associate's + 10
- Extensive hands-on configuring, integrating, troubleshooting, deploying lab automation systems with customers
- Lab automation scheduling software (Cellario, Green Button Go, Momentum, Overlord)
- Architecting deployment standards/test methodology adopted by an org
- C# or other OOP language; scripting, device integration, driver development
- **Hands-on with robotic arm systems, including SCARA and articulated arms**
- Diagnostics across hardware, software, network, integration layers
- Stakeholder coordination; exceptional communication to non-technical audiences
- Up to 20% travel

### Preferred / bonus skills
(Section truncated in guest view — not captured)

### Standards or certifications mentioned
None captured

---
