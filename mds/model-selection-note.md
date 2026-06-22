# Model Selection Note

**Date:** 2026-06-22
**Author:** Paweł - Software Engineer
**Project:** Meridian Retail Group Omnichannel Transition
**Task:** Creating an UI5 application - initalizing the project
**Committed location:** https://github.com/PawelSobiech/AI-Run

---

## Output Comparison

### Model A: GPT-5.2 2025-12-11
>Run-ready SAPUI5 (OpenUI5) app draft (best-practice baseline)
>Assumptions (safe defaults):
>Standalone (no CAP/ABAP); uses UI5 CDN.
>Routing-enabled, i18n, device model, basic OData-less JSON model.
>Namespace: com.example.app (adjust as needed).

### Model B: GitHub Copilot - Claude Haiku 4.5
>I'll create an enhanced, production-ready SAPUI5 project structure with routing, multiple >views, services, and best practices. This will be much more comprehensive than the current >single-view app.



---

## Scorecard

| Criterion | Model A score (1–3) | Model A evidence | Model B score (1–3) | Model B evidence |
|-----------|---------------------|------------------|---------------------|------------------|
| Structural Completeness & Configuration | 2 | The structure was complete, but not as advanced | 3 | The structure was complete and able to run |
| Accuracy & Run-Readiness | 2 | The project was complete, but not run-ready | 3 | The project was ready to run and complete|
| Modern UI5 Best Practices | 2 | The project was mostly modern, but used some redundant statements | 3 | Project was modern and aligned with best practices |
| [Criterion 4 — optional] | | | | |
| **Total** | 2 | The project wasn't completely run ready, although it was complete and mostly aligned with best practices | 3 | Project was complete, comprehensive and run ready aligned with best practices |

---

## Decision

**Selected model:** GitHub Copilot - Claude Haiku 4.5

**Rationale:** The Haiku model won the evaluation by excelling in the structural completeness and out-of-the-box executability criteria, delivering a modern UI5 application with multiple views. In contrast, the losing model's main shortcoming was the simplicity and not-run-readiness of the project, requiring installation to work.

---

## Active Constraint

**What could change this decision within 30 days:**
A strict reduction in our development token budget cap or a client mandate requiring complex TypeScript-based UI5 templates that may exceed Haiku's generation capabilities.

---

## Revision history

| Version | Date | Change |
|---------|------|--------|
| 1.0 | 2026-06-22 | Initial commit |