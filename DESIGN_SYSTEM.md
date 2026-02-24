# Job Notification App — Design System Documentation

**Version:** 1.0  
**Status:** Foundation Complete  
**Last Updated:** February 24, 2026

---

## Overview

This is a premium SaaS design system for a Job Notification App. It is built on principles of **calm, intention, and confidence**—not flashiness, playfulness, or hackathon energy.

The design system is not a product. It is the foundation upon which the product will be built. Every decision here is extensible and replicable.

---

## Design Philosophy

### Calm
- Generous whitespace creates breathing room
- Restful color palette (off-white backgrounds, muted accents)
- Predictable interactions reduce cognitive load
- The interface steps back—your work is the focus

### Intentional
- Every spacing value (8px, 16px, 24px, 40px, 64px) is deliberately chosen
- Every color serves a function—no decorative colors
- No random sizes. No "that looked good" decisions
- Consistency compounds value over time

### Coherent
- Strict design rules create instant recognition
- Users always know what to expect
- The interface feels like one unified product, not a patchwork
- Components are predictable, not surprising

### Confident
- Serif headings convey authority and permanence
- Deep red accent (#8B0000) is bold, not subtle
- Generous typography hierarchy speaks clearly
- We are not asking permission—we are inviting users into a premium experience

---

## Color System

### Constraints
- **Maximum 4 functional colors** across the entire UI
- No gradients. No neon. No high-contrast combinations.
- All colors must pass WCAG AA accessibility standards
- Context determines which color to use, not preference

### Palette

| Purpose | Hex | RGB | Use Cases |
|---------|-----|-----|-----------|
| **Background** | #F7F6F3 | 247, 246, 243 | Page backgrounds, neutral spaces |
| **Primary Text** | #111111 | 17, 17, 17 | Headlines, body text, default text |
| **Secondary Text** | #5A5854 | 90, 88, 84 | Subtext, metadata, disabled states |
| **Tertiary Text** | #8B8781 | 139, 135, 129 | Hints, timestamps, very light content |
| **Accent (Deep Red)** | #8B0000 | 139, 0, 0 | Primary buttons, links, critical actions |
| **Accent Hover** | #6B0000 | 107, 0, 0 | Button hover state for deep red |
| **Success (Muted Green)** | #4A7C59 | 74, 124, 89 | Confirmations, positive states |
| **Success Light** | #E8F0E6 | 232, 240, 230 | Alert backgrounds, badges |
| **Warning (Muted Amber)** | #9B7D2F | 155, 125, 47 | Cautions, pending states |
| **Warning Light** | #F5F1E8 | 245, 241, 232 | Alert backgrounds, badges |
| **Error** | #8B3333 | 139, 51, 51 | Errors, destructive actions |
| **Error Light** | #F5E8E8 | 245, 232, 232 | Alert backgrounds, error hints |
| **Border** | #DDDAD5 | 221, 218, 213 | Default borders, dividers |
| **Border Light** | #EFEFED | 239, 239, 237 | Subtle divisions, hover states |
| **White** | #FFFFFF | 255, 255, 255 | Card backgrounds, modal backgrounds |

### CSS Variables
All colors are defined as CSS custom properties in `css/design-tokens.css`:
```css
--color-background: #F7F6F3;
--color-text-primary: #111111;
--color-accent: #8B0000;
--color-success: #4A7C59;
--color-warning: #9B7D2F;
--color-error: #8B3333;
```

**Usage Rule:** Always use the CSS variable, never hardcode hex codes.

---

## Typography System

### Font Families
- **Headings:** Georgia, Times New Roman, serif
  - Conveys authority, permanence, premium feel
  - Never used for UI controls or small text
- **Body:** System fonts (-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, etc.)
  - Optimized for screen reading
  - Platform-native appearance
  - Always clear and legible

### Heading Hierarchy

| Level | Size | Height | Weight | Usage |
|-------|------|--------|--------|-------|
| H1 | 48px | 1.2 | 400 | Page titles, hero contexts |
| H2 | 36px | 1.2 | 400 | Section headers |
| H3 | 28px | 1.3 | 400 | Subsection headers |
| H4 | 20px | 1.4 | 400 | Card titles, labels |

All headings use `font-weight: 400` (normal). Serif font.

### Body Text Hierarchy

| Level | Size | Height | Color | Usage |
|-------|------|--------|-------|-------|
| Body LG | 18px | 1.8 | Primary | Large descriptive text, emphasis |
| Body MD | 16px | 1.6 | Primary | Default body text, descriptions |
| Body SM | 14px | 1.6 | Secondary/Tertiary | Hints, timestamps, metadata |

### Rules
- **Line-height minimum:** 1.6 for readability
- **Line-length maximum:** 720px for text blocks (readability science)
- **Font weight:** Only use 400 and 500. No 600, 700, 900.
- **Case:** Use sentence case. Never ALL CAPS unless it's metadata (dates, labels).
- **Decoration:** No italics. No underlines. No decorative fonts.
- **Letter-spacing:** Headings get -0.5px to -0.3px (subtle tightening). Body text: normal.

---

## Spacing System

### The Scale
There are exactly **five spacing values**. No exceptions.

| Name | Pixels | Use Cases |
|------|--------|-----------|
| XS | 8px | Gaps between icon + text, tight spacing |
| SM | 16px | Element padding, small gaps |
| MD | 24px | Card padding, section spacing |
| LG | 40px | Page padding, major spacing |
| XL | 64px | Hero spacing, top/bottom margins |

### CSS Variables
```css
--spacing-xs: 8px;
--spacing-sm: 16px;
--spacing-md: 24px;
--spacing-lg: 40px;
--spacing-xl: 64px;
```

### Application Rules
- **Card padding:** Always `--spacing-lg` (40px)
- **Section margin:** Always `--spacing-xl` (64px) for vertical rhythm
- **Button padding:** Horizontal `--spacing-md` (24px), vertical `--spacing-sm` (16px)
- **Form fields:** Padding `--spacing-sm` (16px)
- **Gap between items:** Use the smallest applicable value

### What NOT to Do
- ❌ Never use 13px, 27px, 35px, 50px, or any random value
- ❌ Never nest spacing (e.g., `margin: 24px` + `padding: 16px` on the same element—decide which one)
- ❌ Never use negative margins

---

## Component Library

### Buttons

**Structure:** All buttons use `.btn` base class + modifier

#### Primary Button
```html
<button class="btn btn-primary">Action Label</button>
```
- Background: `--color-accent` (#8B0000)
- Text: White
- Hover: `--color-accent-hover` (#6B0000)
- Size: Padding 16px (v) × 24px (h)
- Radius: 4px
- Use for: Main CTAs, confirmations, primary actions

#### Secondary Button
```html
<button class="btn btn-secondary">Action Label</button>
```
- Background: Transparent
- Border: 1px solid `--color-border`
- Hover: Light background (`--color-border-light`)
- Use for: Alternative actions, cancellations, secondary CTAs

#### Tertiary Button
```html
<button class="btn btn-tertiary">Action Label</button>
```
- Background: Transparent
- Border: None
- Hover: Light background fade
- Use for: Links styled as buttons, tertiary actions, "learn more" prompts

#### Disabled State
All buttons use `opacity: 0.6` and `cursor: not-allowed` when disabled.

#### Large Variant
```html
<button class="btn btn-primary btn-lg">Get Started</button>
```
- Padding: 24px (v) × 40px (h)
- Use for: Hero CTAs, prominent page actions

### Forms & Inputs

#### Text Input
```html
<input type="text" placeholder="Placeholder text">
```
- Border: 1px solid `--color-border`
- Padding: `--spacing-sm` (16px)
- Focus: Border changes to `--color-accent` + shadow
- Radius: 4px
- Font: System sans-serif, 16px

#### Textarea
Same as text input. Minimum height 120px.

#### Label
```html
<label class="form-label">Field Label</label>
```
- Font weight: 500
- Color: `--color-text-primary`
- Margin-bottom: `--spacing-xs` (8px)

#### Hint
```html
<span class="form-hint">Helper text or explanation</span>
```
- Font size: 14px
- Color: `--color-text-secondary`
- Margin-top: `--spacing-xs` (8px)

#### Error State
```html
<input class="error">
<span class="form-error">Error message explaining what went wrong</span>
```
- Border: 1px solid `--color-error`
- Hint color: `--color-error`
- Message must explain the problem AND suggest a fix
- Never blame the user

### Cards

#### Standard Card
```html
<div class="card">
  <div class="card-header">
    <h3>Title</h3>
  </div>
  <div class="card-body">
    <p>Content</p>
  </div>
  <div class="card-footer">
    <button class="btn btn-tertiary">Action</button>
  </div>
</div>
```
- Background: White
- Border: 1px solid `--color-border`
- Radius: 4px
- Padding: `--spacing-lg` (40px)
- No drop shadows

#### Card Hover
- Border changes to darker shade of `--color-border`
- Smooth 200ms transition

#### Empty State Card
```html
<div class="card-empty">
  <h3>No Results</h3>
  <p>Explanation with guidance.</p>
  <button class="btn btn-primary">Next Action</button>
</div>
```
- Text-aligned center
- Always includes a next action
- Never leaves users with a blank screen

### Badges

Inline status indicators. Not buttons.

```html
<span class="badge badge-success">Complete</span>
```

Available variants:
- `.badge-neutral` – Gray (default states)
- `.badge-warning` – Muted amber (in progress)
- `.badge-success` – Muted green (complete)
- `.badge-error` – Red (error/blocked)
- `.badge-accent` – Deep red (featured)

### Alerts

Actionable notifications.

```html
<div class="alert alert-success">
  <h4>Success Message</h4>
  <p>Explanation with next steps</p>
</div>
```

**Rules for alerts:**
- Alerts must explain **what happened** and **what to do next**
- Success: Celebrate the win but keep it brief
- Warning: Explain what needs attention and how to handle it
- Error: Never blame the user. Always suggest a fix.

---

## Layout Structure

### Page Template
Every page follows this structure:

```
┌─ TOP BAR ─────────────────────────────────┐
│ App Name | Progress (X/Y) | Status Badge │
├────────────────────────────────────────────┤
│ CONTEXT HEADER                             │
│ Large Headline + One-line Subtext          │
├────────────────────┬────────────────────────┤
│                    │                        │
│  PRIMARY           │   SECONDARY PANEL      │
│  WORKSPACE         │   (Sidebar)            │
│  (70% width)       │   (30% width)          │
│                    │                        │
│                    │   • Step explanation   │
│                    │   • Copyable prompt    │
│                    │   • Action buttons     │
│                    │                        │
├────────────────────┴────────────────────────┤
│ PROOF FOOTER                               │
│ □ UI Built  □ Logic Working               │
│ □ Test Passed  □ Deployed                  │
└────────────────────────────────────────────┘
```

### Top Bar
- Position: Sticky at top (z-index: 100)
- Height: Auto (content-driven)
- Background: White
- Border: Bottom subtle line
- Grid layout: 3 columns (left | center | right)

**Content:**
- **Left:** App name (small, not a logo, semantic)
- **Center:** Progress indicator (e.g., "Step 2 of 5")
- **Right:** Status badge (Not Started / In Progress / Shipped)

### Context Header
- Padding: `--spacing-xl` (64px) top/bottom
- Background: White
- Border: Bottom subtle line

**Content:**
- **H1:** Large serif headline (max 8 words)
- **Subtext:** One line, secondary color, clear purpose statement
- No marketing language. No hype. Clear utility.

### Primary Workspace
- Width: ~70% of container
- Structure: Vertical stack of `.workspace-section` elements
- Spacing: `--spacing-lg` (40px) between sections

**Sections contain:**
- Clear title (H2 or H3)
- Descriptive paragraph
- Forms, cards, lists, content
- Action buttons (if applicable)

### Secondary Panel (Sidebar)
- Width: ~30% of container
- Stack: Vertical, multiple `.sidebar-panel` elements
- Spacing: `--spacing-lg` (40px) between panels

**Each panel contains:**
- H3 title
- Explanatory paragraph
- Optional: Copyable code/prompt block
- Optional: Action buttons

### Proof Footer
- Padding: `--spacing-xl` (64px)
- Background: White
- Border: Top subtle line
- Content: Checklist grid (2 columns on desktop, 1 on mobile)

**Checklist items:**
- ☐ UI Built – Design system complete, components ready
- ☐ Logic Working – Backend integrated, data flowing
- ☐ Tests Passed – E2E tests, unit tests passing
- ☐ Deployed – Live in production, users using it

---

## Global Interaction Rules

### Transitions
- **Duration:** 150–200ms
- **Easing:** ease-in-out
- **What animates:** Border colors, background colors, opacity, shadows
- **What doesn't:** Layout shifts, large position changes (except on scroll)

### Focus States
- **Outline:** 2px solid `--color-accent`
- **Offset:** 2px from element
- **Visibility:** Must be visible and unmistakable for keyboard users

### Hover States
- Buttons: Background/border color shift
- Cards: Border color darkens slightly
- Links: Underline or color change
- Inputs: Border color shift to `--color-text-secondary`

### Active/Pressed States
- Opacity reduces slightly (0.9–0.95)
- No bounce, no scale animation

### Disabled States
- Opacity: 0.6
- Cursor: `not-allowed`
- No interactive changes on hover

---

## Error & Empty States

### Error Handling
**Every error must:**
1. Explain what went wrong (clear language, no jargon)
2. Tell the user why it happened (if it's their fault, be gentle about it)
3. Show them how to fix it (next steps)
4. Never blame ("You entered," "You forgot," "Invalid")

**Example:**
```html
<div class="alert alert-error">
  <h4>Password doesn't meet requirements</h4>
  <p>Your password must be at least 12 characters and include 
  one number and one symbol. Try adding a number to your current password.</p>
</div>
```

### Empty States
**Every empty state must:**
1. Explain why the screen is empty (context)
2. Provide a clear next action (button, link)
3. Never be blank—always guide the user

**Example:**
```html
<div class="card-empty">
  <h3>No Jobs Found</h3>
  <p>We don't have any job postings matching your current filters. 
  Broaden your search to see more opportunities.</p>
  <button class="btn btn-primary">Edit Filters</button>
</div>
```

---

## Accessibility

### WCAG Compliance
- All text meets WCAG AA contrast ratios
- Focus states are always visible
- Form inputs have associated labels
- Images have meaningful alt text
- Colors are not the only way to convey information (use icons, labels, borders)

### Keyboard Navigation
- All interactive elements are reachable via Tab
- Tab order follows visual/logical flow
- Focus is never trapped
- No keyboard shortcuts without escape hatch

### Screen Readers
- Semantic HTML (`<button>`, `<label>`, `<input>`, not divs pretending to be buttons)
- ARIA labels for icons-only buttons
- Status messages are announced (via `role="status"`)
- Form errors are associated with inputs

---

## File Structure

```
/SaaS
├── index.html                 # Design system showcase
├── css/
│   ├── design-tokens.css      # Color, spacing, typography tokens
│   ├── global.css             # Base styles, utilities
│   ├── components.css         # Button, card, form, badge styles
│   └── layout.css             # Page structure, grid, positioning
├── assets/                    # Images, icons (future)
└── DESIGN_SYSTEM.md          # This file
```

### How to Use

1. **Every new page/component:**
   - Link all four CSS files in this order
   - Use semantic HTML structure
   - Apply spacing & color using CSS variables only
   - No hardcoded values

2. **Creating a new component:**
   - Use naming convention: `.component-name` + `.component-name-variant`
   - Add to `css/components.css`
   - Document usage in this file
   - Test with both light and dark text scenarios

3. **Extending the system:**
   - New colors? Add to tokens, document use case
   - New spacing need? Check if existing scale covers it first
   - New button variant? Ensure it aligns with primary/secondary/tertiary hierarchy

---

## Testing Checklist

Before considering any component "done":

- [ ] Looks correct at 1440px, 1024px, 768px, and 375px viewports
- [ ] Focus states are visible and clear
- [ ] Hover states work on desktop
- [ ] Colors meet WCAG AA contrast
- [ ] No hardcoded colors or spacing values (only CSS variables)
- [ ] Responds to user preferences (reduced motion, high contrast)
- [ ] Works with keyboard-only navigation
- [ ] Error messages are clear and actionable
- [ ] Empty states guide next action

---

## Philosophy & Guardrails

This design system exists to serve users, not trends. It is intentionally boring—and that is the point.

### What We Do
✓ Solve real problems with calm, predictable interfaces  
✓ Respect users' time and attention  
✓ Maintain consistency so users feel confident  
✓ Use whitespace as a design tool, not wasted space  

### What We Don't Do
✗ Add animations because they look cool  
✗ Use gradients or glassmorphism effects  
✗ Mix fonts or create "personality" through decorative choices  
✗ Exceed four colors in the entire UI  
✗ Use spacing values that aren't part of the system  

---

## Next Steps

1. ✅ **Design System Foundation** – Complete
2. ⬜ **Product Features** – Define core workflows
3. ⬜ **Interactive Prototypes** – Build example flows
4. ⬜ **Full Page Examples** – Job board, notification center, settings
5. ⬜ **Development Handoff** – Code implementation
6. ⬜ **Launch** – Beta testing with real users

---

**Built with intention. Designed for the long term.**
