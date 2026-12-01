---
name: design-skill
description: Guidance for producing distinctive, consistent, accessible UI and visual design (web pages, apps, dashboards, landing pages, slides). Use whenever the task is to design or restyle an interface, choose colors or typography, build a layout, or review a design for quality. Helps the agent avoid generic, template-looking output.
---

# Design Skill

This skill tells the agent how to design well before it writes any markup or code.
Follow the workflow in order. Do not skip step 1.

## 1. Understand the brief (before designing)

Answer these in one or two lines each, using the user's request. If something is missing, make a reasonable assumption and state it.

- **Purpose:** what problem does this screen or page solve?
- **Audience:** who uses it, on which device, how often?
- **Tone:** pick one clear direction (e.g. calm and minimal, bold and playful, editorial, technical, warm and friendly). Avoid "modern and clean" as the only answer.
- **Primary action:** the one thing the user should do on this screen.

## 2. Establish design tokens first

Define tokens once, then reuse them everywhere. Never hard-code one-off values.

- **Color:** 1 neutral scale (5-7 steps), 1 primary, 1 accent, plus success / warning / error. Text and background must meet WCAG AA contrast (4.5:1 for body text, 3:1 for large text and UI icons).
- **Typography:** at most 2 font families (one for headings, one for body). Use a modular scale (e.g. 12, 14, 16, 20, 24, 32, 48). Body text 16 px minimum, line-height 1.4-1.6.
- **Spacing:** an 8-point grid (4, 8, 12, 16, 24, 32, 48, 64). Group related items closer than unrelated ones.
- **Radius and elevation:** choose one radius style and 2-3 shadow levels, and keep them consistent.

## 3. Layout and hierarchy

- One clear focal point per screen. Size, weight, and color should rank content: title > key action > supporting text.
- Use a consistent grid (12 columns on desktop, 4 on mobile) and align elements to it.
- Generous whitespace beats borders and boxes. Remove decoration that carries no meaning.
- Design mobile-first, then enlarge. Touch targets at least 44 x 44 px.

## 4. Components and states

Every interactive component needs all states: default, hover, focus (visible outline), active, disabled, loading, error, and empty. Buttons: one primary button per view; others are secondary or text buttons. Forms: visible labels (not placeholder-only), inline error messages, sensible defaults.

## 5. Avoid generic output

Do not default to these without a reason tied to the brief:

- purple-to-blue gradients on white, centered hero with three identical cards;
- system fonts only, or Inter/Roboto for everything with no hierarchy;
- stock emoji used as icons, random drop shadows, rainbow accents;
- lorem ipsum. Write realistic content that fits the product.

Make at least one deliberate, memorable choice (an unusual typeface pairing, a strong color field, a distinctive layout rhythm) and apply it consistently.

## 6. Accessibility checklist

- Contrast meets AA; color is never the only carrier of meaning.
- Everything works with keyboard only; focus order follows reading order.
- Images have alt text; icons that act as buttons have accessible names.
- Respect reduced motion; keep animations under 300 ms and purposeful.
- Support light and dark mode when practical.

## 7. Review before delivering

Check the result against this list and fix what fails:

1. Is the primary action obvious within 3 seconds?
2. Are tokens used consistently (no stray colors, sizes, or spacing)?
3. Does it work at 360 px and at 1440 px width?
4. Are all states and the accessibility checklist covered?
5. Does the design have a distinct identity rather than a template look?

In the final answer, briefly state the chosen tone, the tokens (palette, fonts, spacing), and any assumptions made.

## References

- `references/tokens-example.md` for a ready token set to adapt.
