# Design System Document: High-Impact Editorial

## 1. Overview & Creative North Star
### The Creative North Star: "El Bodegón Digital"
This design system is a high-end editorial tribute to the vibrant, raw energy of Argentine street food culture, translated into a sophisticated marketing agency context. We aren't just building a website; we are crafting a "Digital Bodegón." 

The system moves away from the sterile, corporate "SaaS-look" by embracing **Organic Brutalism**. We break the template through intentional asymmetry, overlapping high-resolution imagery, and a typographic scale that demands attention. The feel is "Cercano" (close) and "Creativo" (creative), using the visual language of a premium burger shop—bold, layered, and full of flavor—to signal that this agency delivers work with real "sustancia."

---

## 2. Colors: The Flavor Palette
Our palette is a curated mix of deep forest greens, charred oranges, and buttery yellows. These aren't just colors; they are ingredients.

- **Primary (`#9c3f00`) & Primary Container (`#ff7a2f`):** Used for "high-heat" moments—CTAs, active states, and brand signatures.
- **Secondary (`#745700`):** The "mustard" that adds zest. Use for highlights and accent labels.
- **Tertiary (`#396455`):** The "leafy green" that provides the professional grounding. This color is our anchor for editorial sections and deep-contrast backgrounds.
- **Neutral Background (`#fdf6e3`):** A warm, off-white "parchment" base that feels premium and tactile, unlike clinical pure white.

### The Rules of Engagement
*   **The "No-Line" Rule:** We do not use 1px solid borders to separate content. Boundaries are defined strictly through background color shifts. For example, a `surface-container-low` section sits directly against a `surface` background.
*   **Surface Hierarchy & Nesting:** Treat the UI as physical layers. A `surface-container-lowest` card should sit on a `surface-container-low` section to create a soft, natural lift.
*   **The "Glass & Gradient" Rule:** To escape the "flat" look, floating elements (like navigation bars or hovering cards) must use Glassmorphism. Apply `surface` colors at 80% opacity with a `backdrop-filter: blur(12px)`.
*   **Signature Textures:** Use subtle linear gradients from `primary` to `primary_container` for main CTAs to give them a "charred" depth that flat color cannot replicate.

---

## 3. Typography: The Editorial Voice
We use typography to set the rhythm of the page. The hierarchy is extreme—headers are massive, body text is breathable.

*   **Display (Epilogue):** Our "Smashed Burger" font. High-impact, bold, and unapologetic. Use `display-lg` (3.5rem) for hero statements.
*   **Headline (Epilogue):** Direct and professional. These should be tight-leading and impactful.
*   **Body (Plus Jakarta Sans):** Modern, clean, and highly legible. This provides the "Professional" balance to the "Creative" headlines.
*   **Label & Title (Plus Jakarta Sans):** Used for metadata and functional UI elements.

**Tone of Voice (Rioplatense):**
The copy should reflect the agency's Argentine roots.
- Instead of "Our Work," use *"Nuestro Laburo."*
- Instead of "Contact Us," use *"Hablemos Posta."*
- Language should be "Voseante" (using *vos*), making the client feel like they are having a coffee in Palermo.

---

## 4. Elevation & Depth
In this system, depth is felt, not seen through harsh shadows.

*   **The Layering Principle:** Stack `surface-container` tiers to create hierarchy. 
    *   *Example:* A work portfolio grid where each item is a `surface_container_highest` block on a `surface` page.
*   **Ambient Shadows:** For floating components, use shadows with a blur radius of 40px and an opacity of 6%. The shadow color must be a tinted version of `on_surface` (a warm dark brown) rather than black.
*   **The "Ghost Border" Fallback:** If a border is required for accessibility, use the `outline_variant` token at 15% opacity. Never use 100% opaque lines.
*   **Glassmorphism:** Use it for the "Top Nav" and "Floating Action Buttons." It allows the vibrant "burger shop" colors to bleed through, integrating the UI into the content.

---

## 5. Components
### Buttons
- **Primary:** Rounded (`xl`: 3rem), using `primary` background with `on_primary` text. No borders.
- **Tertiary:** Text-only with a heavy underline in `secondary_container`.
- **States:** On hover, a Primary button should shift to `primary_dim` and scale slightly (1.02x) to feel "juicy."

### Cards & Lists
- **The Forbid Rule:** Divider lines are strictly prohibited. 
- **Separation:** Use vertical whitespace (using the `xl` or `lg` scale) or a shift from `surface` to `surface_container_low`. 
- **Imagery:** Cards should feature high-contrast photography with `DEFAULT` (1rem) rounded corners. Overlap text elements on top of images using `surface` glassmorphism containers.

### Input Fields
- **Style:** "Pill-shaped" (`full` roundedness).
- **Background:** `surface_container_high`.
- **Active State:** A 2px "Ghost Border" using `primary_container` at 40% opacity.

### Chips & Tags
- Used for "Services" or "Tags."
- Use `tertiary_container` with `on_tertiary_container` text. These should look like premium stickers on a food wrapper.

---

## 6. Do's and Don'ts

### Do
- **Do** overlap elements. A "Yummy" sticker (Graphic element) should partially cover a headline.
- **Do** use Argentine slang in microcopy to build "cercanía."
- **Do** use the `lg` (2rem) and `xl` (3rem) corner radius for large containers to keep the "soft" organic feel.
- **Do** prioritize large-scale photography of "el equipo" (the team) and "el proceso" (the process).

### Don't
- **Don't** use 1px solid lines or dividers. It breaks the "high-end editorial" flow.
- **Don't** use pure black `#000000` for text. Always use `on_surface` or `on_background` for a warmer, more premium feel.
- **Don't** align everything to a rigid center. Use intentional asymmetry—left-aligned headers with right-aligned body text to create visual tension.
- **Don't** use standard "Material Design" blue for links. Everything is orange, green, or mustard.

---
*Director's Note: Remember, we are selling "Sabor Creativo." If the layout feels too safe, add more contrast, increase the font size, and remove a line.*