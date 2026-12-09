---
name: crisp-ui
description: Builds, refines, and reviews web application interfaces using a restrained visual style. Use for dashboard design, component polish, or requests to clean up a crowded, generic, or AI-generated UI.
---

# Crisp UI

Start with two questions the screen should answer at a glance. What does the user most need to know? What should they do next? Use those answers to decide what gets the largest type, the most space, and the primary action. For an audit, report findings. For a build or polish request, apply the changes and inspect the rendered result.

## Establish hierarchy

- Give the page a meaningful H1. On a collections dashboard, “Overdue invoices” can be the H1 and “$18,420 outstanding” the most prominent information. Drop “Good morning” or give it a subordinate role. Use H2 and H3 for actual subsections and keep heading order logical.
- Lead a chart with a useful number or finding. Pair a prominent “$42,800” with a smaller “Monthly revenue” label and enough period context to interpret it. Omit generic titles like “Chart.”
- Allow at most one primary call to action per page. Use secondary buttons for supporting actions and links for navigation. A read-only view can have no primary action.
- Remove eyebrows, including sentence-case ones. Use sentence case for labels and controls. Avoid all caps except where the content calls for it, such as an acronym. Rewrite em dashes and interpunct separators out of authored UI copy.
- Cut subtitles and helper text that repeat what is already clear. Keep instructions that prevent errors. If context earns its place, put the title on the left and a short qualifier on the right, such as “Invoices” and “Last 30 days.” Let them wrap in reading order on narrow screens.

## Set the visual rules

- Use one body-text size wherever possible, one or two font families, and one to three weights. Cap weight at semibold (600). Use no italics. Establish emphasis through placement, scale, and space.
- Start light surfaces at `#FEFEFE` or white. If the primary color warrants a tint, keep it barely perceptible, such as `#FFFEFE` for warm or `#FEFEFF` for cool. Avoid beige. Keep text and controls clearly visible against those surfaces.
- Use at most two primary colors. Favor neutral surfaces. For status, try a small color chip alongside a text label before filling an entire pill. Retain a readable distinction without color.
- Space by relationship. Start with 4 px between an icon and its label, 8 px between related controls, and 16 px between groups. Increase the gap as the relationship weakens. Apply shared spacing tokens across the page.
- Run dividers edge to edge within the section, panel, or list they separate. Put horizontal padding on the content inside each row so the divider reaches both edges and text still shares a gutter.

## Art-direct imagery and icons

- Include art direction in every image-generation prompt, including revisions. Adapt this wording to the subject: “Use flat colors, simple shapes, and minimal detail. Keep any UI sparse. Zoom in on the subject with a tight crop and a nearly front-on view. Avoid hyperrealistic textures and lighting.”
- Prefer SVG for icons and illustrations, including simple animated ones. Use Lottie when the illustration benefits from several parts moving in sequence.
- Keep motion small and brief. For example, let an illustrated envelope flap lift slightly on hover or keyboard focus. On mobile, it can lift once as the illustration scrolls into view. Preserve normal scrolling, keep the resting frame legible, and show it without motion when reduced motion is enabled.

## Build controls and transitions deliberately

- Build dropdowns with a custom trigger, chevron, and popup. Prefer the project's accessible select primitive. Match the intended behavior for choosing a value or invoking a menu action. Verify the accessible name, expanded and selected states, arrow keys, Enter, Escape, focus return, and typeahead for long lists.
- Style link underlines explicitly with a fine line and a deliberate offset. Preserve the underline across wrapped lines, a comfortable click target, and a visible keyboard focus indicator. Use a real button for actions.
- Use Emil Kowalski's animation skill when available. His [practical animation guidance](https://emilkowal.ski/ui/7-practical-animation-tips) also works as a reference. Decide how a component enters, exits, and responds if interrupted. Open a dropdown from its trigger, keep the invalid field in place when its error appears, and restore focus on back navigation. Check retry, dismissal, and rapid reversal. Honor reduced-motion preferences and keep every state understandable without animation.

## Verify the result

- Inspect the rendered page at narrow and wide widths. Trace both outer edges through the header, content, rows, controls, and footer. Check right-aligned values and actions as carefully as left-aligned titles.
- Try a long name, an unbroken email address, a multiword status, a large number, and 200% zoom. Enter a long value and reopen the dropdown. Text must stay inside pills and controls, clear the chevron, and remain available in full. Allow wrapping or reflow before shrinking type.
- Walk the main flow using a keyboard and, when available, a screen reader. Check landmarks, heading order, control names, field errors, focus, and announcements after updates. Give informative images concise alt text, use empty alt text for decorative images, and provide a readable equivalent for meaningful chart data. Say which checks you actually ran.
- For an app launch or site-wide polish, generate and wire up the favicon set. Cover common browser sizes (16, 32, and 48 px), the Apple touch icon (180 px), and manifest icons (192 and 512 px) where applicable. Verify each declared asset resolves and the mark reads at 16 px.
- Inspect the rendered Open Graph tags. Keep the title to the app name, ideally two to five words, preserving a shorter actual brand such as “Crisp.” Write one clear, complete sentence for the description. Skip three-part taglines and em dashes. For Crisp, “Improve your app’s UI instantly.” captures the intended promise.

## Give useful design feedback

Use short, plain-language bullets. Name the element, explain what the user struggles to see or do, and offer one to three specific alternatives you can mock up. If the user insists on a choice that weakens the design, explain the consequence once and respect their decision.

For example, “All four cards have the same size and weight, so the overdue balance is easy to miss. Give the balance its own row, or keep it large and group the other three figures beneath it.” When suggesting a more editorial layout, explain what that would change on this screen.
