---
name: "Prototype Aesthetic Guide"
description: Apply the Prototype Aesthetic Guide for digital product prototypes across App, Web, mini program, C-side consumer products, C-side tools, B-side management systems, dashboards, and brand H5 pages. Use when designing, building, reviewing, or polishing prototypes; choosing aesthetics by product type; balancing clarity, consistency, and delight; deciding when to break grids or use strategic low fidelity; or checking color, typography, spacing, layout, imagery, motion, and red-line constraints.
---

# Prototype Aesthetic Guide

## Overview

Use this skill to make prototype aesthetics serve product intent instead of decoration. The goal is credible realism: prototypes may use placeholders, fake data, and low-fidelity components, but they must keep hierarchy, alignment, spacing, grouping, and interaction intent clear.

For the complete source specification, read `references/prototype.md` when exact matrices, examples, or checklist wording are needed.

## Decision Model

Classify the prototype before designing:

- C-side consumer: ecommerce, social, content, entertainment.
- C-side tool: notes, calendar, productivity, health, personal tools.
- B-side management: CRM, ERP, admin, dashboard, data platform.
- Brand presentation: official site, campaign page, H5, launch page.
- Mixed product: mini program or lightweight app with multiple scene types.

Set the priority order by product type:

- C-side consumer: Delight > Clarity > Consistency.
- C-side tool: Clarity > Consistency > Delight.
- B-side management: Clarity > Consistency > Delight.
- Brand presentation: Delight > Clarity > Consistency.
- Mixed product: decide by page or section. Use consumer aesthetics for discovery or content; use tool/B-side aesthetics for tasks, orders, customer management, data review, or workflow pages.

If the type is unclear, default to Clarity > Consistency > Delight.

## Visual Rules

### C-Side Consumer

- Use medium-high saturation, warm white or light gray backgrounds, richer accent colors, and soft gradients when useful.
- Use larger typography contrast, generous line height, image-led rhythm, friendly rounded shapes, and emotional micro-interactions.
- Avoid dense ungrouped lists and cold enterprise table patterns.

### C-Side Tool

- Use medium-low saturation, white or cool gray backgrounds, one primary color, and limited status colors.
- Use standard sans-serif typography, readable line height, left alignment, lists, grids, standard cards, 8-12px radii, light borders or shadows.
- Avoid decorative typography, heavy gradients, and visual noise that interrupts task flow.

### B-Side Management

- Use low saturation, cool gray or professional dark-blue-tinted neutrals, one restrained primary color, and red/green status colors.
- Prioritize dense information, strict left alignment, right-aligned numbers, compact typography, tables, filters, forms, dashboards, split panes, and tree structures.
- Prefer flat surfaces, thin borders, 0-4px radii, and practical motion at 100-200ms.
- Avoid high-saturation backgrounds, large rounded data tables, elastic animations, and decorative layouts.

### Brand Presentation

- Use high saturation, high contrast, strong composition, bold display typography, immersive imagery, and visual peaks when they serve the story.
- Break grids only when emphasizing one core CTA or emotional moment.
- Return users to familiar interaction patterns after the visual peak.

## Breaking Grid Rules

Break the grid only when it improves prototype decision value:

- Use asymmetry, oversized elements, overlap, or bleed for one core CTA, a major empty-state action, a promotion, or a brand/emotional peak.
- Keep at least 60% of the surrounding layout conventional as a stability anchor.
- Ensure the next step returns to a familiar structure.
- Do not break the grid for high-density B-side dashboards; use compact grids, collapsible panels, and information layering instead.

## Strategic Low Fidelity

Use deliberate roughness to prevent premature visual polish from hijacking validation:

- Concept validation: use gray blocks, placeholder labels, and fake data.
- User testing: use black, white, gray, and one blue action color.
- Data-field validation: keep tables plain and functional.
- Multi-option comparison: keep every option in the same low-fidelity style.
- Placeholder content may be obvious, but must remain aligned, grouped, and hierarchical.

## Red Lines

- Do not use more than two font families in one interface.
- Do not set line height below 1.3.
- Do not use more than three unrelated accent colors on one page.
- Do not mix conflicting radius systems on the same page.
- Do not use decorative motion without state, hierarchy, or spatial meaning.
- Do not create prototype animations longer than 1 second unless explicitly requested.
- Do not mistake low fidelity for disorder.

## Review Checklist

Before delivering:

- State the product type and priority order.
- Verify color, typography, spacing, radius, imagery, and motion match the type.
- Confirm all major content is aligned, grouped, and legible.
- Confirm each page has a clear primary action and next step.
- If breaking the grid, confirm purpose, anchor, and return path.
- If using low fidelity, confirm it supports validation rather than visual confusion.
