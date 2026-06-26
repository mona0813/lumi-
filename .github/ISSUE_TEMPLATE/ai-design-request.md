---
name: AI Design Request
about: Ask an agent to create or refine a design from a GitHub issue
title: "[Design] "
labels: design, ai-agent
assignees: ""
---

<!--
Use this issue to describe one design task clearly enough for an AI agent to act on it.
If you want the GitHub Action to pick this up automatically, add a comment containing:

/design
-->

## Goal

Describe the design result you want.

Example:
Design a high-fidelity dashboard homepage for an AI notes product.

## Product Context

What is this product, who uses it, and what job should this screen help them do?

- Product:
- Target users:
- Main user goal:
- Business or product constraint:

## Figma Reference

Paste exact Figma file, frame, or component links.

- Main reference:
- Design system / component library:
- Relevant existing screen:

## Scope

What should the agent design?

- Page / flow:
- Desktop viewport:
- Mobile viewport:
- Must include:
- Out of scope:

## Visual Direction

Describe the desired look and feel.

- Style:
- Mood:
- Brand traits:
- Color constraints:
- Typography constraints:
- Interaction tone:

## Content

Provide real copy where possible. Avoid placeholder text if this is user-facing.

- Page title:
- Primary CTA:
- Secondary actions:
- Navigation items:
- Key sections:
- Empty / loading / error states:

## Functional Requirements

List the UI behaviors the design needs to support.

-

## Deliverables

Choose what the agent should produce.

- [ ] Design brief
- [ ] Wireframe
- [ ] High-fidelity mockup
- [ ] React implementation
- [ ] HTML/CSS prototype
- [ ] Desktop screenshot
- [ ] Mobile screenshot
- [ ] PR with implementation
- [ ] Issue comment with summary

## Acceptance Criteria

The task is complete when:

- [ ] The design follows the referenced Figma design system where provided.
- [ ] Desktop and mobile layouts are both covered.
- [ ] The design uses real product copy or clearly marked draft copy.
- [ ] Important states are represented.
- [ ] The output includes screenshots or a preview link.

## Agent Instructions

When processing this issue:

1. Read the exact Figma node links, not just the file-level link.
2. Fetch design context and screenshots before generating UI.
3. Reuse existing design tokens, components, spacing, typography, and icon style.
4. Prefer a working prototype or PR over static notes when implementation is requested.
5. Post the result back to this issue with links, screenshots, and any assumptions.

