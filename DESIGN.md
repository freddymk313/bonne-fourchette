# Design System Document: La Bonne Fourchette Elevated Editorial

## 1. Overview & Creative North Star
**Creative North Star: The Modern Griot**
This design system rejects the "cookie-cutter" restaurant template in favor of a high-end editorial experience. It balances the warmth of West African hospitality with the precision of a Michelin-starred Parisian bistro. We move beyond simple grids to embrace **The Modern Griot**—a storyteller’s approach to UI characterized by intentional asymmetry, organic layering, and a rhythmic use of white space that mimics a curated luxury magazine.

The goal is to transition the user from a mere "customer" to an "honored guest." By utilizing sophisticated depth and tonal shifts instead of rigid lines, the system feels breathable, intimate, and custom-tailored.

---

## 2. Colors
Our palette is rooted in the earth but refined through a premium lens. We utilize Material Design naming conventions to manage functional roles.

*   **Primary (#1a3d2b):** Deep Forest Green. Used for brand authority, primary CTAs, and headers.
*   **Secondary (#d4a017):** Golden Amber. Used for accents, highlights, and moments of warmth.
*   **Surface (#faf6ef):** Warm Cream. Our base canvas, providing a softer, more intimate feel than pure white.
*   **Tertiary (#2c2c2a):** Charcoal. Reserved for high-contrast text and grounding elements.

### The "No-Line" Rule
Standard 1px solid borders are strictly prohibited for sectioning. To separate a menu from a hero section or a reservation block, use **background color shifts** only (e.g., a `surface-container-low` section sitting on a `surface` background). This creates a seamless, high-end feel.

### Surface Hierarchy & Nesting
Treat the UI as physical layers of fine paper.
*   **Level 0 (Surface):** The main page background.
*   **Level 1 (Surface-Container-Low):** Large content blocks (e.g., the "Our Culture" section).
*   **Level 2 (Surface-Container-Highest):** High-priority interactive cards or "floating" notifications.

### The "Glass & Gradient" Rule
To add "soul," primary buttons or hero backgrounds may utilize a subtle linear gradient transitioning from `primary` (#1a3d2b) to `primary-container` (#2b4e3b). For floating navigation overlays, use **Glassmorphism**: a semi-transparent `surface` color with a `20px` backdrop-blur to keep the experience feeling lightweight and integrated.

---

## 3. Typography
The type system is a dialogue between the heritage of 'Playfair Display' and the modern efficiency of 'Inter'.

*   **Display (Playfair Display):** Set with tight letter-spacing (-2%). Used for "hook" copy. It should feel like an editorial headline.
*   **Headline & Title (Playfair Display):** These convey the bistro’s elegance. Use `headline-lg` for menu categories to ground the guest in the brand's voice.
*   **Body & Label (Inter):** Clean, highly legible, and objective. Use `body-md` for ingredient descriptions. The contrast between the serif headers and sans-serif body text creates an authoritative, trustworthy hierarchy.

---

## 4. Elevation & Depth
We eschew traditional drop shadows for **Tonal Layering**.

*   **The Layering Principle:** Depth is achieved by stacking. A `surface-container-lowest` card placed on a `surface-container-low` background provides a soft, natural lift without a single pixel of shadow.
*   **Ambient Shadows:** Where a floating effect is required (e.g., a "Book a Table" pill), use an **Extra-Diffused Shadow**: `0px 12px 32px rgba(44, 44, 42, 0.06)`. This mimics soft, overhead bistro lighting.
*   **The "Ghost Border" Fallback:** If a border is required for accessibility, use the `outline-variant` token at **15% opacity**. Never use 100% opaque lines.
*   **Intentional Asymmetry:** Reference the image layouts but break the grid. Offset food photography so it overlaps the boundary between two surface colors to create a custom, $10,000-plus feel.

---

## 5. Components

### Buttons
*   **Primary:** Pill-shaped (`rounded-full`), `primary` background, `on-primary` text. State changes should involve a subtle shift to `primary-container`.
*   **Secondary:** Pill-shaped, `surface-container-highest` background with a `secondary` (Amber) text color.
*   **Tertiary:** No background. `primary` text with a 2px underline that expands on hover.

### Menu Cards & Lists
*   **Forbid Divider Lines:** Do not use dotted or solid lines between menu items. Instead, use `2.5rem` (xl) vertical spacing.
*   **The Signature Dish Highlight:** Use a `surface-container-low` rounded box with a `secondary` left-accent bar to denote "Chef's Specials."

### Input Fields
*   **Style:** Minimalist. Only a bottom-border using the `outline-variant` at 40% opacity. 
*   **Labels:** Use `label-md` in `secondary` (Amber) to guide the eye without cluttering the form.

### Signature Component: The "Heritage Overlay"
A specialized image component where a high-resolution food photo (with `rounded-lg`) is slightly overlapped by a `surface-container-lowest` card containing the dish's story and price. This creates the "layered paper" effect central to this design system.

---

## 6. Do's and Don'ts

### Do:
*   **Use Generous White Space:** If a section feels crowded, double the padding. Premium experiences require "breathing room."
*   **Layer Images:** Allow photos to break the container edges and overlap background color transitions.
*   **Use Subtle Tints:** Ensure shadows are tinted with `tertiary` (Charcoal) rather than pure black to maintain a warm, intimate atmosphere.

### Don't:
*   **Don't use 1px borders:** Rely on color blocks and elevation to define structure.
*   **Don't use standard "Card" containers:** Avoid the "box inside a box" look. Use full-bleed background shifts for sections instead.
*   **Don't use default Inter for headings:** Always use 'Playfair Display' for headlines to maintain the upscale African Bistro identity.
*   **Don't use high-contrast shadows:** If the shadow is the first thing you see, it’s too dark. It should be felt, not seen.