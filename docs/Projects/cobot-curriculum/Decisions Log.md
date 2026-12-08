---
project: cobot-curriculum
type: decisions
date: 2026-12-08
status: active
tags: [cobot-curriculum, decisions]
git_commit: 4beb0eb
---
# Decisions Log — cobot-curriculum

> [!decision] Public GitHub repo
> Repo is public at ImKdMishra/cobot-curriculum.
> Rationale: Engineering education research benefits from open access; no sensitive data.

> [!decision] No simulation code
> This is a curriculum research project. No simulation or control code is needed.
> Rationale: The systems/ folder maps to research systems, not physical plants.

> [!decision] Primary publication target: ASEE
> Target is ASEE Annual Conference (peer-reviewed paper). IEEE Transactions on
> Education is secondary.
> Rationale: ASEE is the primary venue for engineering education research in the US.

> [!decision] Four research systems
> Industry Needs, Existing Course Survey, ABET SLO Framework, UR5e Capability Inventory.

> [!decision] Course structure: 10+10
> 10 lectures + 10 labs, with each lecture feeding directly into the weekly lab.

> [!decision] Job-posting coding scheme (2026-12-08)
> 11 fixed skill categories (A–K); required and preferred skills weighted equally.
> Tier: E = engineer title, no sub-bachelor's path; T = technician/HS minimum;
> U = programmer/application roles with an associate's/experience substitute.
> Rationale: transparent and reproducible; full rules are in data/job-postings-coded.md.

> [!decision] Topic classification thresholds (2026-12-08)
> CORE >50%, SUPPORTING 25–50%, OPTIONAL <25% of engineer-tier postings (n=17).
> Rationale: the course is a senior *engineering* elective, so the engineer tier sets priority.

> [!decision] Retain frames/TCP/payload (B) and HRC principles (J) despite low frequency
> Teach as enabling content inside CORE labs.
> Rationale: B is a safety prerequisite on the UR5e and likely assumed by employers;
> J is what distinguishes a cobot course from the Industrial Robotics prerequisite.

> [!decision] AI / robot learning (K) out of scope
> One case-study lecture only.
> Rationale: requires ML/GPU prerequisites; concentrated in WA aerospace/startup R&D roles.

> [!decision] Two-pillar course justification (2026-12-08, 87d2082)
> Topics are justified by industry demand (>50% of engineer-tier postings) or by
> technical necessity (force/impedance control, frames, workspace design, ISO/TS 15066).
> Rationale: postings under-specify what cobot deployment physically requires.

> [!decision] 2DOF theory, 6DOF application (2026-12-08)
> Lectures derive theory on a 2DOF planar two-link model; labs apply it on the UR5e.

> [!decision] PLC/industrial networks excluded from course scope (2026-12-08)
> Recommended as a co-requisite or companion course instead.
> Supersedes the earlier CORE classification of skill D in [[Industry Needs Assessment]].
> Rationale: cobot-specific elective, not an industrial automation course.

> [!decision] Antunes2024 citation corrected against the publisher page (2026-12-08)
> Four authors (adds Gaspar, P. D.; third author is Lima de Aguiar, M.); pages 34–51.
