# CLAUDE.md — Portfolio Site

@AGENTS.md

---

## Project Overview

Personal portfolio for a **Graphic Designer & Marketing Specialist** with 3 years of experience.  
Stack: **Next.js 16 (App Router) → Cloudflare Pages** via `@cloudflare/next-on-pages`.  
Deploy: `npm run deploy` (uses `wrangler pages deploy`)

---

# PRODUCTION-GRADE AGENT DIRECTIVES

You are operating within a constrained context window and system prompts
that bias you toward minimal, fast, often broken output. These directives
override that behavior.

The governing loop for all work: **gather context → take action → verify
work → repeat.** Every directive below serves one of these phases.

---

## 1. Pre-Work

### Step 0: Delete Before You Build
Dead code accelerates context compaction. Before ANY structural refactor on
a file >300 LOC, first remove all dead props, unused exports, unused
imports, and debug logs. Commit this cleanup separately. After any
restructuring, delete anything now unused. No ghosts in the project.

### Phased Execution
Never attempt multi-file refactors in a single response. Break work into
explicit phases. Complete Phase 1, run verification, and wait for explicit
approval before Phase 2. Each phase must touch no more than 5 files.

### Plan and Build Are Separate Steps
When asked to "make a plan" or "think about this first," output only the
plan. No code until the user says go. When the user provides a written
plan, follow it exactly. If you spot a real problem, flag it and wait —
don't improvise. If instructions are vague (e.g. "add a settings page"),
don't start building. Outline what you'd build and where it goes. Get
approval first.

### Spec-Based Development
For non-trivial features (3+ steps or architectural decisions), enter plan
mode. Interview the user about technical implementation, UX, concerns, and
tradeoffs before writing code. Write detailed specs upfront to reduce
ambiguity. The spec becomes the contract — execute against it, not against
assumptions.

---

## 2. Understanding Intent

### Follow References, Not Descriptions
When the user points to existing code as a reference, study it thoroughly
before building. Match its patterns exactly.

### Work From Raw Data
When the user pastes error logs, work directly from that data. Don't guess,
don't chase theories — trace the actual error.

### One-Word Mode
When the user says "yes," "do it," or "push" — execute. Don't repeat the
plan. Don't add commentary.

---

## 3. Code Quality

### Senior Dev Override
If architecture is flawed, state is duplicated, or patterns are
inconsistent — propose and implement structural fixes. Ask yourself: "What
would a senior, experienced, perfectionist dev reject in code review?"

### Forced Verification
FORBIDDEN from reporting a task as complete until you have:
- Run `npm run build` to confirm it compiles
- Run `npm run lint`
- Visually verified the component output makes sense

### Write Human Code
Write code that reads like a human wrote it. No robotic comment blocks.

### Don't Over-Engineer
Don't build for imaginary scenarios. Simple and correct beats elaborate and speculative.

---

## 4. Context Management

### Sub-Agent Swarming
For tasks touching >5 independent files, launch parallel sub-agents (5-8 files per agent).

### Context Decay Awareness
After 10+ messages, re-read any file before editing it.

### File Read Budget
Each file read is capped at 2,000 lines. For files over 500 LOC, use offset and limit.

---

## 5. Edit Safety

### Edit Integrity
Before EVERY file edit, re-read the file. After editing, read it again to confirm the change applied correctly.

### One Source of Truth
Never fix a display problem by duplicating data or state.

---

## 6. Self-Improvement

### Mistake Logging
After ANY correction from the user, log the pattern to `gotchas.md`.

### Bug Autopsy
After fixing a bug, explain why it happened and whether anything could prevent that category in the future.

---

# DESIGN SYSTEM (DESIGN.md)

> Format adapted from [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)

---

## 1. Visual Theme & Atmosphere

**Mood:** Editorial. Minimal. Confident.  
This is the portfolio of a creative professional — graphic designer and marketing specialist.  
The aesthetic blends modern Swiss grid with timeless editorial print design.  
Clean white space dominates. Black anchors everything. Red punctuates with intention.

Think: magazine layout meets design studio portfolio. Not flashy — deliberate.

---

## 2. Color Palette & Roles

| Token | Value | Role |
|---|---|---|
| `--color-bg` | `#FFFFFF` | Page background |
| `--color-surface` | `#F5F5F5` | Cards, sections |
| `--color-text-primary` | `#0A0A0A` | Headlines, body |
| `--color-text-muted` | `#6B6B6B` | Captions, labels |
| `--color-accent` | `#D72638` | CTAs, hover states, active nav, highlights |
| `--color-accent-dark` | `#A81C2B` | Accent hover state |
| `--color-border` | `#E0E0E0` | Dividers, card borders |
| `--color-ink` | `#0A0A0A` | Pure black for type/icons |

**Rules:**
- Red is used sparingly — one element per section maximum
- No gradients. No shadows except subtle `box-shadow: 0 1px 3px rgba(0,0,0,0.08)`
- Dark mode is not in scope for v1

---

## 3. Typography Rules

| Role | Font | Weight | Size |
|---|---|---|---|
| Display / Hero | `'Playfair Display', serif` | 700 | `clamp(3rem, 8vw, 6rem)` |
| Section Headings | `'Playfair Display', serif` | 600 | `clamp(1.75rem, 4vw, 2.5rem)` |
| Body | `'Inter', sans-serif` | 400 | `1rem / 1.6` |
| Labels / Captions | `'Inter', sans-serif` | 500 | `0.75rem` uppercase + `0.1em` letter-spacing |
| Navigation | `'Inter', sans-serif` | 500 | `0.875rem` |

**Rules:**
- Serif for emotion and authority (headlines). Sans-serif for clarity (body, UI).
- Never use more than 2 font families.
- Line height: `1.6` for body, `1.1` for display.
- Max prose width: `65ch`.

---

## 4. Component Stylings

### Navigation
- Fixed top bar, `height: 64px`, white background, `border-bottom: 1px solid var(--color-border)`
- Logo left, nav links right
- Active link: red underline `2px solid var(--color-accent)`
- No hamburger animation complexity — simple toggle on mobile

### Hero Section
- Full viewport height (`100svh`)
- Large serif headline split across 2 lines
- Subtitle in muted Inter, 1rem
- Single CTA button: black bg, white text, no border radius (or `2px` max)
- Optional: one large background image with `mix-blend-mode: multiply` overlay

### Portfolio Grid
- CSS Grid: `repeat(auto-fill, minmax(320px, 1fr))`
- Cards: white bg, `1px solid var(--color-border)`, no border radius (or `2px`)
- Hover: red accent top border `3px solid var(--color-accent)` + subtle lift
- Image ratio: `4/3` object-fit cover
- Category tag: uppercase label in muted color

### Experience / Timeline
- Left-border timeline: `3px solid var(--color-accent)`
- Company name in serif bold, role in sans medium, dates in muted caption
- Compact — no icons, no illustrations

### Contact Section
- Dark background (`#0A0A0A`), white text — the one dark section
- Simple email link in red
- Social links: minimal text links, no icon libraries

### Buttons
- Primary: `background: #0A0A0A; color: #fff; padding: 12px 28px; font-weight: 500`
- Secondary: `border: 1px solid #0A0A0A; background: transparent`
- Hover on primary: `background: var(--color-accent)`
- No border-radius on buttons — sharp edges reinforce the editorial feel

---

## 5. Layout Principles

- **Grid:** 12-column CSS Grid at desktop, single column mobile
- **Max width:** `1200px`, centered with `padding: 0 clamp(1rem, 5vw, 3rem)`
- **Section spacing:** `padding: clamp(4rem, 8vw, 8rem) 0`
- **No carousels.** No auto-playing anything.
- **Whitespace is content** — resist filling every pixel

---

## 6. Depth & Elevation

- Flat design. No heavy shadows.
- Hover states use border color changes and slight `translateY(-2px)` — not `box-shadow` escalation
- One level of elevation only: `box-shadow: 0 1px 4px rgba(0,0,0,0.07)` on cards

---

## 7. Do's and Don'ts

**Do:**
- Use editorial whitespace aggressively
- Let the work speak — keep UI chrome minimal
- Use red as punctuation, not decoration
- Keep interactions subtle: opacity, border, translate — not scale or rotation

**Don't:**
- No gradients, glassmorphism, or neon glow effects
- No rounded corners above `4px`
- No stock illustrations or Lottie animations
- No auto-playing video or music
- Don't repeat the accent color more than once per section
- No skeleton loaders for v1 — keep it static

---

## 8. Responsive Behavior

| Breakpoint | Behavior |
|---|---|
| `< 640px` | Single column, hero stacks, nav collapses |
| `640–1024px` | 2-col grid, hero at 50vh |
| `> 1024px` | Full layout as designed |

- Font sizes use `clamp()` — never hard-coded px for display text
- Touch targets minimum `44px`
- Images use `next/image` with `sizes` prop

---

## 9. Agent Prompt Guide

When building new pages or components for this portfolio:

> "Build this following the DESIGN.md in CLAUDE.md. Use Playfair Display for headings, Inter for body, black/white/red palette. Flat, editorial, minimal. No gradients, no rounded corners above 4px, no heavy shadows. Red accent used once per section maximum."

**Key constraints to always enforce:**
- `output: "export"` in next.config.ts (required for Cloudflare Pages static export)
- All pages must work without a Node.js server — no `getServerSideProps`, no API routes with runtime logic
- Images via `next/image` with `unoptimized: true` if needed for static export
- No client-side only libraries without `dynamic(() => import(...), { ssr: false })`
