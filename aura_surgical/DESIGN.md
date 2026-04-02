# Design System Document: The Clinical Editorial

## 1. Overview & Creative North Star
**Creative North Star: "The Empathetic Authority"**

This design system rejects the cold, sterile "template" look of traditional medical portals. Instead, it adopts a **High-End Editorial** aesthetic—blending the precision of a surgical environment with the warmth of high-touch patient care. 

We break the rigid grid through **Intentional Asymmetry**. By utilizing generous white space (negative space) and overlapping elements (e.g., a high-quality medical portrait partially breaking the boundary of a `surface-container`), we create a layout that feels bespoke and fluid. The goal is to guide the patient’s eye through a narrative of trust and expertise, rather than a list of features.

---

## 2. Colors & Surface Philosophy
The palette balances the deep authority of Navy (`primary`) with the modern, sterile precision of Teal (`secondary`), grounded by warm, skin-tone neutrals (`surface`) to "humanize" the digital experience.

### The "No-Line" Rule
**Strict Mandate:** Designers are prohibited from using 1px solid borders to define sections. 
*   **The Technique:** Boundaries must be established through background shifts. Transition from `surface` to `surface-container-low` to define a new content area. This creates a sophisticated, "borderless" interface that feels expansive.

### Surface Hierarchy & Nesting
Treat the UI as physical layers of fine paper and frosted glass.
*   **Level 0 (Base):** `surface` (#faf9f6) – The canvas.
*   **Level 1 (Sections):** `surface-container-low` (#f4f3f1) – For large content blocks.
*   **Level 2 (Cards/Interaction):** `surface-container-lowest` (#ffffff) – Used to make critical information "pop" against the warmer base.

### The "Glass & Gradient" Rule
To avoid a flat, "out-of-the-box" look:
*   **Navigation & Overlays:** Use `surface_container_lowest` at 80% opacity with a `backdrop-blur` of 20px. This "Glassmorphism" creates a sense of depth and modernity.
*   **Signature Polish:** Primary CTAs should utilize a subtle linear gradient from `primary` (#003461) to `primary_container` (#004b87) at a 135-degree angle. This adds "soul" and visual weight that a flat hex code cannot achieve.

---

## 3. Typography
We utilize a pairing of **Manrope** (Display/Headlines) for an authoritative, modern feel and **Inter** (Body/Labels) for clinical legibility.

*   **Display-LG (Manrope, 3.5rem):** Reserved for hero value propositions. Use `on_surface` with tight letter-spacing (-0.02em) for an editorial impact.
*   **Headline-MD (Manrope, 1.75rem):** For section headers. Use `primary` to reinforce brand trust.
*   **Body-LG (Inter, 1rem):** The workhorse for patient education. Line height should be generous (1.6) to ensure the text "breathes" on the warm neutral background.
*   **Label-MD (Inter, 0.75rem):** All-caps with 0.05em letter-spacing for category tags (e.g., "PROCEDURES" or "PATIENT INFO").

---

## 4. Elevation & Depth
We convey hierarchy through **Tonal Layering** rather than shadows.

*   **The Layering Principle:** Place a `surface-container-lowest` card (Pure White) on a `surface-container-low` background (Warm Neutral). The natural contrast creates a "soft lift" without the need for heavy drop shadows.
*   **Ambient Shadows:** If an element must float (e.g., a booking modal), use a diffused shadow: `box-shadow: 0 20px 40px rgba(0, 52, 97, 0.06);`. Note the use of a Navy tint (`primary`) in the shadow to mimic natural light reflection.
*   **The "Ghost Border" Fallback:** If a divider is essential for accessibility, use `outline_variant` (#c2c6d1) at **15% opacity**. It should be felt, not seen.

---

## 5. Components

### Buttons
*   **Primary:** Gradient (`primary` to `primary_container`), `xl` roundedness (1.5rem). Text: `on_primary`. 
*   **Secondary:** Ghost style. Transparent background with a `primary` label. On hover, transition to `surface-container-high`.
*   **Interaction:** Use a subtle scale-down effect (0.98) on click to provide tactile feedback.

### Cards (The "Editorial" Card)
*   **Rule:** Forbid divider lines. 
*   **Style:** Background `surface-container-lowest`, `lg` roundedness (1rem). Use `spacing-6` (2rem) for internal padding. Vertical hierarchy is established solely through typography scale and `spacing-3` between elements.

### Specialized Components: The "Procedure Highlight"
*   **Concept:** A large-format card using `secondary_container` (Teal) with 20% opacity. 
*   **Imagery:** Use high-quality, high-key medical photography with `xl` rounded corners, slightly overlapping the card edge to break the grid.

### Input Fields
*   **Style:** `surface-container-highest` background. No border.
*   **Focus State:** A 2px "Ghost Border" using `primary` at 40% opacity.

---

## 6. Do's and Don'ts

### Do:
*   **Do** use asymmetrical layouts where text blocks are offset from images.
*   **Do** prioritize "Breathing Room." If in doubt, increase spacing by one level on the `spacing scale`.
*   **Do** use the `secondary` (Teal) color for "Human" elements (patient testimonials, recovery tips).

### Don't:
*   **Don't** use 100% black (#000000) for text. Always use `on_surface` (#1a1c1a) for a softer, more premium feel.
*   **Don't** use standard "drop shadows" (e.g., `rgba(0,0,0,0.5)`). They look dated and cheap.
*   **Don't** use dividers between list items. Use the `spacing-4` (1.4rem) scale to create visual separation through white space.
*   **Don't** use sharp corners. Every element should feel approachable; use the `DEFAULT` (0.5rem) or `lg` (1rem) roundedness tokens.

---

## 7. Spacing & Rhythm
The system relies on a **Soft Grid**. Use `spacing-12` (4rem) for section gaps and `spacing-4` (1.4rem) for internal component spacing. This generous rhythm ensures the patient never feels overwhelmed by clinical information.