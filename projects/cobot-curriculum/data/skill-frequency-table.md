---
project: cobot-curriculum
type: data
date: 2026-12-08
tags: [cobot-curriculum, industry-needs, frequency]
git_commit: 675d314
---
# Skill Frequency Table

Computed from `job-postings-coded.md`. N = 25 postings (14 WA, 11 national);
engineer tier n = 17, technician n = 5, unknown n = 3. Ties are listed in
alphabetical order.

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

**Tier focus rule.** Compare % of engineer postings (n=17) with % of non-engineer
postings (technician + unknown, n=8). *Engineer* = engineer % is at least 2× the
non-engineer %. *Both* = within a factor of 2. No category reached *Technician*
(non-engineer % at least 2× engineer %).

### Supporting breakdown

| Skill | % engineer (n=17) | % tech + unknown (n=8) | Tech only (n=5) | WA % (n=14) | National % (n=11) |
|-------|------|------|------|------|------|
| A | 65% | 50% | 1/5 | 36% | 91% |
| D | 59% | 62% | 2/5 | 50% | 73% |
| G | 53% | 75% | 3/5 | 57% | 64% |
| C | 59% | 25% | 0/5 | 43% | 55% |
| H | 65% | 12% | 0/5 | 50% | 45% |
| F | 41% | 38% | 0/5 | 36% | 45% |
| E | 35% | 25% | 0/5 | 36% | 27% |
| I | 47% | 0% | 0/5 | 43% | 18% |
| J | 24% | 12% | 0/5 | 21% | 18% |
| K | 24% | 12% | 1/5 | 29% | 9% |
| B | 18% | 12% | 0/5 | 7% | 27% |

## Key findings
- **Integration skills dominate.** Robot programming, PLC/industrial-network integration,
  and commissioning each appear in 60% of postings (15/25). Among engineer postings, the
  top five are programming and vision (65%), then safety and PLC (59%), then
  commissioning (53%). Employers hire for robots embedded in automation cells, not for
  stand-alone arms.
- **Cobot-specific HRC content is rare.** Force/impedance control, F/T sensing, and
  collaborative workspace limits appear in only 5/25 postings (20%). ISO/TS 15066 is
  named once (P13). Safety demand is real (48% overall, 59% engineer), but it is framed
  as general machine safety (ISO 13849, safeguarding, safety PLCs, risk assessment), not
  collaborative operation.
- **Process methods mark the engineer tier.** DOE, PFMEA, capability, and cycle-time
  analysis appear in 47% of engineer postings and in none of the 8 technician/unknown
  postings. Vision (65% vs 12%) and safety design (59% vs 25%) separate the tiers in the
  same way. Technician demand centers on commissioning, PLC troubleshooting, and
  maintenance.
- **WA and national demand differ in emphasis.** National postings, mostly integrators
  and OEM programmers, are programming-heavy (91% vs 36% WA). WA postings lean toward
  process methods (43% vs 18%) and AI/robot learning (29% vs 9%), reflecting the
  aerospace and startup concentration in the WA sample (Blue Origin ×3, Janicki ×2).
- **Universal Robots is named by brand in 10/25 postings, but almost always alongside
  other OEMs** (9/10 also list FANUC, ABB, or KUKA). Demand is for transferable,
  multi-vendor robot skills, so a UR5e course should teach concepts that transfer
  beyond URScript.
