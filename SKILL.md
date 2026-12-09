---
name: crisp-ui
description: Builds, refines, and reviews web application interfaces using a restrained visual style. Use for dashboard design, component polish, or requests to clean up a crowded, generic, or AI-generated UI.
---

# Crisp UI

Name the one or two things someone came to this screen to learn or do. At first squint, can you tell which matters most? For an audit, point to what draws the eye and what gets buried. For a build or polish request, change the screen, open it, and check again.

## Make a few strong decisions

1. **Choose the statement piece.** It might be a single overdue balance, a tightly cropped product photo, or one hand-drawn illustration. Give it scale and room. Keep the surrounding controls familiar enough that the user can get on with the task.
2. **Reduce the number of treatments.** Look for a tinted card, accent stripe, icon tile, and filled badge all announcing the same thing. Remove each in turn. If you can still tell what matters, leave it out. Keep the signal that carries meaning, including error text and keyboard focus. Reuse that decision everywhere the same condition appears.
3. **Compose the whole page.** On consumer sites, try the center and the corners first. For a record release, the sleeve and play button could share a central axis, with the artist at top left and the track list at top right. Keep the space between them open. Use shared gutters. On a phone, let the corners fold into a header and the content follow in reading order. Never pin something over content just to keep it in a corner.
4. **Reveal detail when it earns the space.** An invoice can show the amount, due date, and payment action up front. Let the user open the line items. Keep anything that changes the decision, such as a payment fee, visible before they act.

## Establish hierarchy

- Give the page a meaningful H1. On a collections dashboard, “Overdue invoices” can be the H1 and “$18,420 outstanding” the most prominent information. Drop “Good morning” or give it a subordinate role. Use H2 and H3 for actual subsections and keep heading order logical.
- Lead a chart with a useful number or finding. Pair a prominent “$42,800” with a smaller “Monthly revenue” label and enough period context to interpret it. Omit generic titles like “Chart.”
- Allow at most one primary call to action per page. Use secondary buttons for supporting actions and links for navigation. A read-only view can have no primary action.
- Remove eyebrows, including sentence-case ones. Use sentence case for labels and controls. Avoid all caps except where the content calls for it, such as an acronym. Rewrite em dashes and interpunct separators out of authored UI copy.
- Cut subtitles and helper text that repeat what is already clear. Keep instructions that prevent errors. If context earns its place, put the title on the left and a short qualifier on the right, such as “Invoices” and “Last 30 days.” Let them wrap in reading order on narrow screens.

## Set the visual rules

- Use one body-text size wherever possible, one or two font families, and one to three weights. Cap weight at semibold (600). Use no italics. Establish emphasis through placement, scale, and space.
- Check text rendering at actual size after the font loads. Inspect small labels, numerals, and light text on a dark button. Start with the browser’s default anti-aliasing. If the project applies a [font-smoothing override](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/font-smooth), compare it on and off on a supported device. If letters look faint or fuzzy, check contrast, the loaded weight, and any scale transform left on the text.
- Start light surfaces at `#FEFEFE` or white. If the primary color warrants a tint, keep it barely perceptible, such as `#FFFEFE` for warm or `#FEFEFF` for cool. Avoid beige. Keep text and controls clearly visible against those surfaces.
- Use at most two primary colors. For status, put a small color chip inline beside a plain text label, such as an amber dot beside “Pending.” Align its visible center with the letters. The word should make sense if the color disappears. Reserve filled controls for actions that deserve the emphasis.
- Never use drop shadows. Check default styles on cards, menus, dialogs, sticky headers, icons, and hover states. Use whitespace between sections, a fine border around an open menu, or a flat backdrop behind a modal. Keep a visible focus outline.
- Space by relationship. Start with 4 px between an icon and its label, 8 px between related controls, and 16 px between groups. Increase the gap as the relationship weakens. Apply shared spacing tokens across the page.
- Run dividers edge to edge within the section, panel, or list they separate. Put horizontal padding on the content inside each row so the divider reaches both edges and text still shares a gutter.

## Art-direct imagery and icons

- Include art direction in every image-generation prompt, including revisions. Adapt this wording to the subject: “Use flat colors, simple shapes, and minimal detail. Keep any UI sparse. Zoom in on the subject with a tight crop and a nearly front-on view. Avoid hyperrealistic textures and lighting.”
- Prefer SVG for icons and illustrations, including simple animated ones. Use Lottie when the illustration benefits from several parts moving in sequence.
- Use clean inline SVG icons where they help someone recognize an action. Match stroke weight, size, and color across a row. Skip the tile behind the icon. Check the visible paths beside the label at actual size. A chevron can sit low even when its SVG box is centered. Hide redundant icons from screen readers and give icon-only controls an accessible name.
- For hand-drawn SVG illustrations, start with a few bold strokes and a recognizable silhouette. Try a tapered end or a slightly irregular contour for subtle brush texture. Check it at the smallest display size. If the detail reads as speckle, simplify the path. Keep utility icons clean.
- Keep motion small and brief. For example, let an illustrated envelope flap lift slightly on hover or keyboard focus. On mobile, it can lift once as the illustration scrolls into view. Preserve normal scrolling, keep the resting frame legible, and show it without motion when reduced motion is enabled.

## Build controls and transitions deliberately

- Build dropdowns with a custom trigger, chevron, and popup. Prefer the project's accessible select primitive. Match the intended behavior for choosing a value or invoking a menu action. Verify the accessible name, expanded and selected states, arrow keys, Enter, Escape, focus return, and typeahead for long lists.
- Style link underlines explicitly with a fine line and a deliberate offset. Preserve the underline across wrapped lines, a comfortable click target, and a visible keyboard focus indicator. Use a real button for actions.
- Use Emil Kowalski's animation skill when available. His [practical animation guidance](https://emilkowal.ski/ui/7-practical-animation-tips) also works as a reference. Decide how a component enters, exits, and responds if interrupted. Open a dropdown from its trigger, keep the invalid field in place when its error appears, and restore focus on back navigation. Check retry, dismissal, and rapid reversal. Honor reduced-motion preferences and keep every state understandable without animation.

## Verify the result

- **Always check alignment by eye.** Open the rendered page at phone and desktop widths. Trace the left gutter from title to first row and the right gutter from header action to final value. Then inspect one row at actual size, including the icon, label, chip, number, and chevron. Repeat with a wrapped label and an open menu. Fix drift at the shared container first. An optical adjustment belongs on the glyph only if its box already lines up. If you only have a screenshot, name the widths and states you could not inspect.
- **Check what the browser downloads.** On a cold load, inspect the largest image requests. For a heavy raster asset, resize it to the dimensions the layout needs and encode a WebP candidate. Compare transferred bytes and inspect the crop, edges, and texture at display size. Ship the smaller version that holds up. Use responsive sources for different widths, reserve the image dimensions to prevent layout shifts, and lazy-load offscreen images. Load the main hero image promptly. See the [image performance guide](https://web.dev/learn/performance/image-performance).
- **Check what moves.** Open, close, and scroll past animated elements on a narrow screen. If a small effect causes a hitch, simplify it. A chevron rotation needs only a CSS transform. Avoid adding an animation runtime or a live texture filter for that job.
- Try a long name, an unbroken email address, a multiword status, a large number, and 200% zoom. Enter a long value and reopen the dropdown. Text must stay inside pills and controls, clear the chevron, and remain available in full. Allow wrapping or reflow before shrinking type.
- Follow an unsuccessful action through recovery. For a failed payment, keep the entered values, explain what happened beside the relevant control, and make the next step clear. Check empty, loading, and error views for the same alignment and care as the successful view.
- Walk the main flow using a keyboard and, when available, a screen reader. Check landmarks, heading order, control names, field errors, focus, and announcements after updates. Give informative images concise alt text, use empty alt text for decorative images, and provide a readable equivalent for meaningful chart data. Say which checks you actually ran.
- For an app launch or site-wide polish, generate and wire up the favicon set. Cover common browser sizes (16, 32, and 48 px), the Apple touch icon (180 px), and manifest icons (192 and 512 px) where applicable. Verify each declared asset resolves and the mark reads at 16 px.
- Inspect the rendered Open Graph tags. Keep the title to the app name, ideally two to five words, preserving a shorter actual brand such as “Crisp.” Write one clear, complete sentence for the description. Skip three-part taglines and em dashes. For Crisp, “Improve your app’s UI instantly.” captures the intended promise.

## Give useful design feedback

Use short, plain-language bullets. Name the element, explain what the user struggles to see or do, and offer one to three specific alternatives you can mock up. If the user insists on a choice that weakens the design, explain the consequence once and respect their decision.

For example, “All four cards have the same size and weight, so the overdue balance is easy to miss. Give the balance its own row, or keep it large and group the other three figures beneath it.” When suggesting a more editorial layout, explain what that would change on this screen.
