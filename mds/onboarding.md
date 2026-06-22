# Onboarding Baseline

**Date:** 2026-06-21
**Name:** Pawel Sobiech
**Role:** Software Engineer
**Primary skill (Deep role):** Engineering

## Maturity Self-Read (project: Meridian Retail Group Omnichannel Transition)

| # | Dimension | Level (L1 / L2 / L3) | Evidence (one sentence) |
|---|-----------|----------------------|-------------------------|
| 1 | AI Capabilities | L1 | AI usage is restricted to ad-hoc, individual developer assistance due to client security policies, with no integrated AI systems in our commerce platform. |
| 2 | Reusability | L1 | There are no shared prompt libraries, templates, or reusable AI-driven code components established within our development squads. |
| 3 | AI Champions | L1 | No formal AI advocates or structured enablement paths exist, leaving AI usage entirely to individual engineer initiative. |
| 4 | Performance Tracking | L1 | We do not measure or track the impact, adoption rate, or developer productivity gains of AI usage on this project. |
| 5 | DAU (Daily Active Use) | L1 | Daily active use of AI tools is untracked and strictly voluntary, resulting in very low and scattered daily active engagement. |

**Weakest dimension:** AI Capabilities (and Reusability) - Because of strict security constraints and a lack of integrated workflows, team members run isolated, individual queries without any structured sharing of prompts, templates, or learnings.

## What I Expect From This Course

As a UI5 Software Engineer, I expect this course to change how I design, develop, and refactor frontend components during major legacy-to-cloud migrations. Instead of manually translating legacy SAP ECC data flows and bespoke storefront layouts into modern, decoupled headless UI5 structures, I want to learn how to securely leverage AI to accelerate component scaffolding, generate robust unit tests, and quickly map data schemas to UI5 models. This will allow me to shift my focus from writing repetitive boilerplate and migration glue-code to optimizing frontend performance, accessibility, and high-quality user experiences.

## Tool Setup

| # | Tool | Verified? (Y/N) |
|---|------|------------------|
| 1 | Chat assistant (DIAL): one prompt run | Y |
| 2 | IDE + coding agent: one AI completion accepted | Y |
| 3 | Claude via CodeMie: one message routed | Y |
| 4 | DIAL API key: one model call succeeded | Y |

## Running Case

**One-paragraph scope:** The scenario focuses on modernizing the user-facing storefronts and store-associate companion applications for Meridian Retail Group (MRG) as they transition to a unified, headless commerce platform. The value hypothesis is that delivering real-time, consolidated UI data feeds will eliminate the 7% "click & collect" cancellations due to phantom stock and enable POS staff to look up unified loyalty accounts without manual data re-entry. The codebase consists of responsive UI5 applications integrated with an Apollo GraphQL gateway, communicating with AWS EKS microservices and a legacy SAP ERP (inventory ground truth). The team context is a large, multi-partner team (~80 people) with mixed seniority levels, meaning that establishing robust frontend patterns, rapid onboarding, and reliable knowledge transfer is critical.

**Gut-check:** 
Value hypothesis: Clear (reducing 7% pickup cancellation rate and streamlining checkout operations).
User-facing surface: Responsive UI5 web application and internal store associate POS interfaces.
Codebase: A modern SAPUI5/UI5 frontend architecture interacting with headless APIs (commercetools, Apollo GraphQL).
Data: Headless commercetools, real-time inventory sync from legacy SAP ERP, and Segment CDP.
Team context: Large, distributed team (80+ people, 6 product squads) with varying levels of seniority, requiring highly readable, standardized frontend components.
Gaps: The main challenge is managing real-time inventory updates and state reconciliation on the UI5 client when the underlying SAP ERP runs on a slow, read-only sync, while still ensuring a smooth and resilient user experience without causing POS downtime.