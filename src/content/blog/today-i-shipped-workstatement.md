---
title: "Today I Shipped WorkStatement.com"
description: "Why I built WorkStatement.com: a consistent SOW/PWS skeleton, 16 downloadable Word templates, live DIDFinder.com links, and a browser-local linter."
pubDate: 2026-12-16
tags: ["Software", "Engineering", "Defense"]
---

If you have ever worked on a government or enterprise contract as a Program Manager, Systems Engineer, or Contracting Officer, you know how most Statements of Work actually get written.

Someone digs up a six-year-old SOW from a shared drive, runs Find and Replace on the program name, and calls it a draft. By the time the RFP goes out, it still has a cancelled DID (`DI-MGMT-81650`), an unpriced training module from an unrelated program, and a provisioning clause that contradicts Section 3.

Or someone takes a prescriptive SOW, swaps the letters SOW to PWS, and calls it "performance-based" while still dictating 60-minute weekly status meetings. Every document invents its own numbering from scratch, so Program Management is 3.4 in one solicitation and 3.7 in the next, and GFP or Data Rights get dropped altogether. Meanwhile, Section 2.0 turns into a dumping ground of 200-page guidebooks that never get translated into actual Section 3.0 requirements.

And if you go looking online for a clean Word document to start from, you get two-page commercial templates that would never survive a real DoW/DoD acquisition, a DCMA review, or a GAO bid protest.

Today I shipped [WorkStatement.com](https://workstatement.com). It is a free template library, playbook, and local linter for writing SOOs, SOWs, and PWSs that actually hold up.

## One numbering skeleton across every contract

Across all 16 SOW and PWS templates (from Hardware Subsystem Redesign and Build-to-Print Manufacturing to Agile DevSecOps, AI/ML & Autonomy, Depot MRO, Cybersecurity RMF/SOC, and MILCON Design-Build), the numbering never drifts:

- **3.1** Core Mission / Technical Execution
- **3.2** Systems Engineering, MOSA, Digital Engineering (ASoT) & CM
- **3.3** Test, Verification, Validation & Producibility / QA
- **3.4** System Safety, Environmental & Human Systems Integration (ESOH / HSI)
- **3.5** Program Management, Meetings, Schedule & Cost Controls
- **3.6** Data Management (DAL) & Intellectual Property / Data Rights (GRID)
- **3.7** Security, Cybersecurity, OPSEC, DD 254 & C-SCRM
- **3.8** Integrated Product Support, Sustainment, Training & Transition
- **3.9** GFP / GFI / GFE & Buyer Obligations
- **3.10** Place/Hours, Travel, Non-Personal Services, OCI & Key Personnel

If a section does not apply to your contract, you never delete it or renumber everything below it. You leave it in place with clean `[RESERVED]` language. Learn the skeleton once, and you always know where every requirement lives.

## Real engineering standards baked into the templates

MIL-HDBK-245E is a handbook, not dogma. I designed the templates from first principles while following MIL-STD-881F closely, and baked modern engineering requirements directly into the downloadable `.docx` files:

- **Hardware & Manufacturing:** MIL-STD-31000C Level-3 TDPs, 10 U.S.C. § 4401 MOSA and Unlimited-Rights ICDs, DoDI 5000.97 Digital Engineering ASoT, explicit TRPP (`DI-SESS-82168`) and 3-tier RFA closure rules, separated meeting agendas/minutes/TIMs, FAR 52.209-3 AS9102C FAI hold gates with bilateral 10-day buyer review clocks, MIL-STD-1916, AS9103B Gage R&R/Cpk, and SAE AS5553E/AS6174A counterfeit controls.
- **Software & DevSecOps:** DoDI 5000.87 MVP vs. operational MVCR (under one year), replacing story-point velocity SLAs with enforceable DORA, flow, and recidivism AQLs, timed DoDI 8531.01 KEV/CVE SLAs, OSCAL cATO, SBOM and open-source license gates, and quarterly clean-room builds on buyer runners.
- **AI/ML & Autonomous Systems:** ODD/OOD boundaries, DoDI 5000.61 TVT and M&S VV&A, probability calibration (ECE), human-machine teaming trust calibration, runtime assurance with STPA safety, MITRE ATLAS, CycloneDX AIBOM, and a tailorable DoDD 3000.09 toggle.

## Clean Word (.docx) downloads and live DID links

Core CDRLs and verified active ASSIST DIDs are written directly into their respective Section 3.x prose and reconciled 1:1 in Appendix B. No orphan deliverables, no ghost DIDs, and no cancelled numbers. Every `DI-XXXX-XXXXX` links straight to its official spec on my sister site, [DIDFinder.com](https://didfinder.com).

Hit download and you have a clean Word document you can actually start editing right away.

## A browser-local linter that keeps your files private

In `/builder`, you can drop any existing `.docx` work statement into the red-team linter (`WS-LINT`) and audit it 100% locally in your browser. Zero data leaves your machine.

It flags passive voice, weasel words, orphan or ghost CDRLs, missing buyer review clocks, IP lock-in, and internal scope contradictions. You can also use the builder to assemble a fresh SOW/PWS plus a standalone QASP `.docx` from scratch.

## Why I built it

Acquisition teams do not need another 150-page policy PDF sitting on SharePoint. They need solid starting material grounded in real engineering standards that you can actually put to work on Monday morning.

*(Note: WorkStatement.com is an independent, unofficial practitioner resource and is not affiliated with or endorsed by the U.S. Government or DoW/DoD.)*

If you write or review work statements, give it a spin, run your last SOW through the local linter, and let me know what is missing:

- [WorkStatement.com](https://workstatement.com)
- [DIDFinder.com](https://didfinder.com) (search 1,300+ official DoD DIDs)
