---
title: "Today I Shipped WorkStatement.com"
description: "Why I built WorkStatement.com: a consistent SOW/PWS skeleton, 16 downloadable Word templates, live DIDFinder.com links, and a browser-local linter."
pubDate: 2026-12-16
tags: ["Software", "Engineering", "Defense"]
---

Writing a solid Statement of Work or PWS is still way harder than it should be.

If you have ever worked as a Program Manager, Systems Engineer, or Contracting Officer, you know how this usually goes:

- Someone pulls a six-year-old SOW off a shared drive, runs Find & Replace on the program name, and accidentally leaves behind a cancelled DID (`DI-MGMT-81650`), an unpriced training module, and a contradictory provisioning clause.
- Someone takes a prescriptive SOW, swaps "SOW" for "PWS," and calls it performance-based while still micromanaging 60-minute weekly status meetings.
- Every work statement invents its own numbering from scratch. Program Management is Section 3.4 in one RFP, Section 3.7 in the next, and GFP or Data Rights never make it into the document at all.
- Teams dump 200-page engineering guidebooks into Section 2.0 without translating MOSA, Digital Engineering, RFA closure rules, or Cyber DT&E into actual Section 3.0 requirements.

And when you search online for a clean starting point, you mostly find two-page commercial templates that would never survive a real DoW/DoD acquisition, a DCMA review, or a GAO bid protest.

Today I shipped [WorkStatement.com](https://workstatement.com), an open, practitioner-built playbook and template library designed to help teams structure, audit, and download clean SOOs, SOWs, and PWSs.

## What Makes It Useful

### 1. One Consistent Skeleton (1.0 to 5.0 and Fixed 3.1 to 3.10)

Across all 16 SOW and PWS templates (from Hardware Redesign and Build-to-Print Manufacturing to Agile DevSecOps, AI/ML and Autonomy, Depot MRO, Cybersecurity RMF/SOC, and MILCON Design-Build), the section numbering stays fixed:

- **3.1:** Core Mission / Technical Execution
- **3.2:** Systems Engineering, MOSA, Digital Engineering (ASoT), and Configuration Management
- **3.3:** Test, Verification, Validation, and Producibility / QA
- **3.4:** System Safety, Environmental, and Human Systems Integration (ESOH / HSI)
- **3.5:** Program Management, Meetings, Schedule, and Cost Controls
- **3.6:** Data Management (DAL) and Intellectual Property / Data Rights (GRID)
- **3.7:** Security, Cybersecurity, OPSEC, DD 254, and C-SCRM
- **3.8:** Integrated Product Support, Sustainment, Training, and Transition
- **3.9:** GFP, GFI, GFE, and Buyer Obligations
- **3.10:** Place/Hours, Travel, Non-Personal Services, OCI, and Key Personnel

If a section does not apply to your contract, it is never deleted or renumbered. It stays in place with clear `[RESERVED]` language. Learn the structure once, and you always know where every requirement lives.

### 2. Real DoW/DoD Engineering Baked Into the Word Downloads

MIL-HDBK-245E is a handbook, not dogma, so I structured these from first principles while following MIL-STD-881F closely. The templates put real engineering mechanics right into the downloadable `.docx` files:

- **Hardware and Manufacturing:** MIL-STD-31000C Level-3 TDPs, 10 U.S.C. § 4401 MOSA and Unlimited-Rights ICDs, DoDI 5000.97 Digital Engineering repositories, explicit TRPP (`DI-SESS-82168`) and 3-tier RFA closure protocols, separated meeting agendas and minutes, FAR 52.209-3 AS9102C FAI hold gates with bilateral 10-day buyer review clocks, MIL-STD-1916, AS9103B Gage R&R and Cpk, and SAE AS5553E / AS6174A counterfeit controls.
- **Software and DevSecOps:** DoDI 5000.87 MVP vs. 1-year operational MVCR, replacing story-point velocity SLAs with DORA, flow, and recidivism metrics, timed DoDI 8531.01 KEV/CVE SLAs, OSCAL cATO, SBOM and OSS license gates, and quarterly clean-room builds on buyer runners.
- **AI/ML and Autonomous Systems:** ODD/OOD boundaries, DoDI 5000.61 dataset and M&S VV&A, probability calibration (ECE), human-machine teaming trust calibration, runtime assurance and STPA safety, MITRE ATLAS, CycloneDX AIBOM, and an optional DoDD 3000.09 toggle.

### 3. Ready-to-Tailor Word (.docx) Downloads + DIDFinder.com Integration

Core CDRLs and verified active ASSIST DIDs are written directly into their Section 3.x prose and reconciled 1-to-1 in Appendix B, with zero orphan deliverables and zero cancelled DIDs. Every `DI-XXXX-XXXXX` links straight to its official spec on my sister site, [DIDFinder.com](https://didfinder.com). Hit Download Word (`.docx`) and start tailoring right away.

### 4. Local, Zero-Egress Red-Team Linter (WS-LINT)

You can drop any existing `.docx` draft into `/builder` to check it 100% locally in your browser (nothing leaves your machine) for passive voice, weasel words, orphan or ghost CDRLs, missing review clocks, IP lock-in, and internal scope contradictions. You can also assemble a new SOW/PWS and standalone QASP `.docx` from scratch.

## Why I Built It

Acquisition teams do not need another 150-page policy PDF sitting on SharePoint. They need better starting material that reflects real engineering practice and is ready to use on Monday morning.

*(Note: WorkStatement.com is an independent, unofficial practitioner resource and is not affiliated with or endorsed by the U.S. Government or DoW/DoD.)*

Take a look, download a template, run an old SOW through the local linter, and let me know what is missing:

- [WorkStatement.com](https://workstatement.com)
- [DIDFinder.com](https://didfinder.com) (sister site for searching 1,300+ official DoD DIDs)
