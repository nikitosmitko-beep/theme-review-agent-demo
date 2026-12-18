# theme-review-agent: approval-gated Shopify theme edits (demo)

A workflow for Shopify retainer work. A task (for example from ClickUp) becomes a proposal from a local LLM. A reviewer gives feedback in plain language, the model produces a new revision, and **nothing is published without fresh approval of that exact revision**. Only a sandboxed test theme can be written to.

> This repository shows the workflow and the screens. The source code is in a private repository and can be shown on a call or shared on request.

| 1. Proposal (v1) | 2. Feedback → revision (v2), approval cleared |
|---|---|
| ![Proposal](screenshots/proposal-v1.png) | ![Revision](screenshots/revision-v2-after-feedback.png) |

## Key behaviours
- **Field-level diff** of the Liquid section settings (headline, button label…) with automatic checks: plain text only, 1–70 characters, at least one real change.
- **Feedback clears approval** before the model runs; a failed model call keeps the feedback for retry and never silently falls back.
- **Approve, publish locally and stage to test theme are separate actions**, each bound to the task and the latest revision; stale actions are rejected.
- **Shopify Admin GraphQL adapter** writes only to an explicitly configured *unpublished* test theme. It checks the theme's ID, name and role before upload and reads the files back after writing. There is no theme activation.
- **ClickUp adapter:** import a task, post revision updates, pull reviewer comments by ID.
- Runs fully **offline** (rule-based simulated agent) or with a **local model via Ollama**; no cloud keys needed.

## Quality
12 automated tests over real local HTTP: repeated revisions, model errors, competing releases, retraction, task isolation, reload from disk, adapter contracts.

**Stack:** Node.js 24 (no dependencies) · Shopify Liquid / Admin GraphQL · ClickUp API · Ollama
