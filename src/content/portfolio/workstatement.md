---
title: "WorkStatement.com"
description: "An open playbook, 16 downloadable SOW/PWS Word templates, and a browser-local red-team linter for government and enterprise acquisitions."
category: "web-app"
date: 2026-12-16
externalUrl: "https://workstatement.com"
order: 5
---

Most bad Statements of Work start the same way: someone pulls a six-year-old file off a shared drive, runs Find & Replace on the program name, and accidentally leaves behind cancelled DIDs, contradictory clauses, and broken numbering.

I built [WorkStatement.com](https://workstatement.com) as a clean, practitioner-built starting point for Program Managers, Systems Engineers, and Contracting Officers writing SOOs, SOWs, and PWSs.

## What it includes

- **One consistent numbering skeleton.** Across all 16 SOW and PWS templates (from Hardware Redesign and Build-to-Print Manufacturing to Agile DevSecOps, AI/ML and Autonomy, Depot MRO, Cybersecurity RMF/SOC, and MILCON Design-Build), Sections 1.0 to 5.0 and 3.1 to 3.10 never drift. Unused sections stay in place as `[RESERVED]`.
- **Real engineering standards in the Word downloads.** Built from first principles following MIL-STD-881F, with modern hardware, software/DevSecOps, and AI/ML requirements written directly into downloadable `.docx` files.
- **Reconciled CDRLs and live DID links.** Core CDRLs and verified active ASSIST DIDs are written into Section 3.x prose and matched 1-to-1 in Appendix B, with every `DI-XXXX-XXXXX` linking directly to its spec on [DIDFinder.com](/projects/didfinder).
- **Local, zero-egress red-team linter (`WS-LINT`).** Drop any `.docx` draft into `/builder` to audit it 100% locally in your browser (nothing leaves your machine) for passive voice, weasel words, orphan CDRLs, missing review clocks, IP lock-in, and scope contradictions, or assemble a fresh SOW/PWS and standalone QASP `.docx` from scratch.

*(Note: WorkStatement.com is an independent, unofficial practitioner resource and is not affiliated with or endorsed by the U.S. Government or DoW/DoD.)*

Read more about why I built it in [Today I Shipped WorkStatement.com](/blog/today-i-shipped-workstatement), or try it live at [workstatement.com](https://workstatement.com).
