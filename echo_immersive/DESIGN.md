# Design System Specification: High-End Immersive Mobile OS

## 1. Overview & Creative North Star: "The Kinetic Void"
The Creative North Star for this system is **The Kinetic Void**. This is not a flat application; it is a pressurized, multi-dimensional environment. By blending the spatial depth of Apple Vision Pro with the high-utility data visualization of Tesla’s interface and the neon-etched austerity of Cyberpunk minimalism, we move beyond the "app" and into a "digital cockpit."

To break the "template" look, we reject the rigid grid in favor of **Intentional Asymmetry**. Larger display elements should bleed off-edge or overlap with floating glass modules. We use extreme typographic contrast—pairing massive, airy display type with tiny, high-precision micro-labels—to create an editorial feel that commands authority.

---

## 2. Colors & The Luminance Theory
Our palette is rooted in the absence of light, where color is treated as an emissive energy source rather than a pigment.

### The Palette (Material Design Mapping)
*   **Background (The Void):** `#131318` (Surface). All layouts start here.
*   **Primary (Neon Violet):** `#dcb8ff` (Text/Icons) / `#8A2BE2` (Primary Container). Used for "Active State" energy.
*   **Secondary (Electric Blue):** `#00FFFF` (Secondary/Fixed). Used for telemetry, data, and precision-tracking.
*   **Tertiary (Emergency Red):** `#FF3131` (Tertiary Container). Reserved exclusively for critical alerts and the central action button.

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders for sectioning. Boundaries must be defined solely through:
1.  **Background Shifts:** A `surface_container_low` card sitting on a `surface` background.
2.  **Tonal Transitions:** Using the hierarchy of `surface_container_lowest` to `highest` to imply depth.
3.  **Glow Radius:** A soft, 20px outer bloom in the accent color to define a hit area.

### Glass & Gradient Implementation
Main CTAs and hero backgrounds must utilize a **Linear Gradient** (45°): `primary` to `primary_container`. This provides a "liquid" feel that flat hex codes cannot replicate. Floating elements must use **Glassmorphism**: `surface_variant` at 40% opacity with a `backdrop-filter: blur(20px)`.

---

## 3. Typography: The Editorial Scale
We pair **Space Grotesk** (Display/Headlines) for a technical, futuristic edge with **Inter** (Body/Labels) for maximum legibility.

*   **Display (Space Grotesk):** `display-lg` (3.5rem) and `display-md` (2.75rem). Use `-0.02em` letter spacing. These are your "Hero" moments.
*   **Headlines (Space Grotesk):** `headline-lg` (2rem). Use for section titles.
*   **Body (Inter):** `body-lg` (1rem). Set with `+0.01em` tracking to achieve that "airy" premium feel.
*   **Labels (Inter):** `label-md` (0.75rem). Use `uppercase` with `+0.05em` letter spacing for technical data points to mimic Tesla-style instrumentation.

---

## 4. Elevation & Depth: Tonal Layering
We do not use drop shadows to indicate "height"; we use **Light Physics**.

### The Layering Principle
*   **Level 0 (The Floor):** `surface` (#131318).
*   **Level 1 (The Deck):** `surface_container_low`. Used for grouping large content blocks.
*   **Level 2 (The Floating Module):** `surface_container_highest`. Used for interactive cards.
*   **Level 3 (The Overlay):** Semi-transparent `primary_container` with `glassmorphism` blur.

### Ambient Shadows & Ghost Borders
When a "Floating Capsule" requires a shadow, it must be a **Tinted Ambient Glow**.
*   **Color:** `primary` at 8% opacity.
*   **Blur:** 40px to 60px.
*   **The Ghost Border:** If a container requires definition against a similar tone, use `outline_variant` at **15% opacity**. This creates a "specular highlight" on the edge of the glass rather than a physical line.

---

## 5. Components

### The Capsule Button (Primary)
*   **Shape:** `roundedness.full`.
*   **Styling:** Gradient fill (`primary` to `primary_container`).
*   **State:** On press, increase the `shadow-glow` radius. Use `on_primary` for text.

### The Central Emergency Button
*   **Visuals:** A circular floating orb using `tertiary_container` (#ca0016).
*   **Effect:** A breathing pulse animation using a 30px outer glow of `tertiary` (#ffb4ab) at 20% opacity.
*   **Placement:** Fixed center of the bottom navigation, elevated by `spacing.10`.

### Data-Rich Cards
*   **Rule:** Forbid divider lines.
*   **Structure:** Use `spacing.4` to `spacing.6` for internal padding. Separate content blocks using a transition from `surface_container_high` to `surface_container_low`.
*   **Interaction:** Subtle parallax on scroll; the background image or data-viz moves at 0.9x speed relative to the card frame.

### Input Fields
*   **Style:** Minimalist "Underline" or "Glass Capsule."
*   **Focus State:** The `outline` transitions from `outline_variant` to a glowing `secondary` (Electric Blue) underline. Helper text should appear in `label-sm` with a subtle fade-in animation.

---

## 6. Do’s and Don’ts

### Do:
*   **Do** use extreme vertical whitespace (`spacing.16` or `20`) to separate major narrative beats.
*   **Do** allow images and 3D assets to overlap container boundaries to create a sense of "spatial" immersion.
*   **Do** use `secondary_fixed` (Electric Blue) for all numeric data and telemetry to ensure it feels like a precision instrument.

### Don't:
*   **Don't** use 100% opaque black or grey. Everything must have a hint of the "Midnight Blue" tint to maintain the atmosphere.
*   **Don't** use standard "Material" ripple effects. Use soft, expanding radial gradients for touch feedback.
*   **Don't** use sharp 90-degree corners. Even the smallest element must have at least `roundedness.sm` (0.5rem) to maintain the "molded glass" aesthetic.
*   **Don't** use "flat" buttons. Every interactive surface must have either a tonal shift, a glass blur, or a subtle glow to indicate its Z-axis position.