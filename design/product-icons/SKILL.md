---
name: product-icons
description: Choose, match, audit, fix or draw product UI icons as SVG (and the React, Vue or other wrappers around them) so they fit the host icon set. Covers reuse before drawing, effective stroke math, the conventions of Lucide, Heroicons, Radix, Phosphor, Material Symbols and SF Symbols, clean SVG construction (transparent cutouts, scoped ids, currentColor paint, optimizer pitfalls), optical balance, light, dark and forced-colors checks, accessibility and honest verification.
metadata:
  version: "1.1.0"
  updated: "2027-01-01"
  tags: "icons, svg, iconography, lucide, heroicons, radix-icons, phosphor, material-symbols, sf-symbols, svgo, design-systems, accessibility, dark-mode, forced-colors, rtl"
---

# Product icons: choose, match, draw and verify SVG icons

Use this whenever you choose, match, audit, fix or draw product icons: SVG files, icon components
and wrappers, or a custom icon family. Judge every icon beside real text, at the size it is used,
on light and dark surfaces.

**Checked:** the library conventions below were measured from the published files (lucide-static
1.96.0, heroicons 2.2.0, @phosphor-icons/core 2.1.1, Radix Icons from its repository). The
cutout, id-collision and forced-colors behaviour was rendered in Chrome, and the optimizer
behaviour run with SVGO 3.3.5 and 4.1.0. Material Symbols and SF Symbols facts come from Google's
and Apple's documentation.

> **Language note.** The samples are SVG, HTML, CSS and Python. They are examples: use the
> project's own framework, wrapper and language. The SVG and CSS rules carry over unchanged.

## Scope

These instructions apply only to icon work in the task at hand: choosing, matching, auditing,
fixing or drawing icons, their SVG files and wrappers, and the CSS slot they sit in. The user's
request and the host project's own instructions (its README, AGENTS.md, CLAUDE.md, design system
or contributing rules) take precedence: where they conflict, follow them and mention the conflict
in your feedback. Nothing here asks you to change anything outside that scope: no agent or tool
settings, instruction files, unrelated code or credentials. Do not upgrade or swap the icon
library, or restyle the rest of the UI, unless that was asked.

## 1. Host first: where an icon comes from

Inspect the installed icon package, the `<Icon>` wrapper, the design tokens and neighbouring SVGs
before drawing anything. Then, in this order:

1. **Reuse** the installed library (Lucide, Heroicons, Radix, Phosphor, Material Symbols, SF
   Symbols) for standard concepts, and keep the project's existing icon-to-concept bindings. Do not
   mix two libraries on one surface: follow the one the surrounding UI uses.
2. **Use the authoritative asset** if the glyph already exists in a design export or the repo.
3. **Draw a custom match** only for a real gap. Match the host's grid, effective stroke, live-area
   padding, caps and joins, corner radii and paint (sections 3 and 4).
4. **Adjacent assets** keep their own rules. Brand marks, favicons and cursors keep their
   expressive proportions: do not force them onto the UI icon grid. Keep intentional pixel sprites
   unless conversion was asked. Never redraw or alter another company's logo: use its official
   asset under its brand guidelines.

Check the license of every source. Lucide is ISC; Heroicons, Radix Icons and Phosphor are MIT;
Material Symbols is Apache 2.0. **SF Symbols are licensed for apps on Apple platforms only**, and
Apple forbids them, and look-alikes, in app icons, logos and other trademark uses. Never copy them
into a web, Android or cross-platform set.

## 2. Choose the symbol before the shape

- **Name the concept first.** Decide whether the icon shows the object, its current state or the
  next action, and name the nearest concept it could be confused with.
- **Label or icon.** If the visible label already makes the distinction and the icon adds no clear
  cue, use the label alone. Keep a text label whenever the metaphor is ambiguous on its own.
- **Test without the label.** For a non-standard concept, compare two or three distinct metaphors
  as silhouettes at the real size (for example 16 px) without labels, and write down what else
  each could mean. Then check the winner beside the real label and the neighbouring icons.

## 3. Stroke math and host conventions

The stroke you see is the stroke width scaled by the rendered size:

```text
effective_stroke_px = stroke_width × rendered_size_px / viewBox_height
```

A Lucide icon (`viewBox` 24, stroke 2) drawn at 16 px has a 1.33 px stroke. A custom icon on a
16 grid with stroke 1.5 renders at 1.5 px beside it: visibly heavier. Either draw on the host's
grid with its stroke, or hit the same effective stroke and scale the padding with it.

| Set | Grid and paint (measured) | Effective stroke | Match on |
|---|---|---|---|
| Lucide | `viewBox` 24, `fill="none"`, `stroke="currentColor"`, stroke 2, round caps and joins | 1.33 px at 16, 2 px at 24 | Its design guide: at least 1 px padding, one stroke width, rectangle radius 2. `lucide-react` has `absoluteStrokeWidth` to keep the stroke constant across sizes |
| Heroicons | Outline: `viewBox` 24, stroke 1.5, round. Solid: 24; mini: 20; micro: 16 (filled) | Outline 1.0 px at 16, 1.5 px at 24 | Use the variant made for the slot size instead of scaling another |
| Radix Icons | `viewBox` 15, filled paths, stems 1 unit (e.g. `minus` is 1 unit tall) | 1 px at 15 px | Built for 15 px; keep filled paths and 1-unit stems |
| Phosphor | `viewBox` 256, filled outlines in six weights (thin, light, regular, bold, fill, duotone) | Weight is baked into the paths | Duotone: the secondary layer uses `opacity="0.2"` (an `opacity` attribute, not `fill-opacity`) |
| Material Symbols | Variable font: `FILL` 0–1, `wght` 100–700, `GRAD` −25 to 200, `opsz` 20–48 | Set by `wght` and `opsz` | Match `opsz` to the rendered size, and `wght` and `FILL` to the neighbours. Google suggests a low grade (−25) for light symbols on dark backgrounds |
| SF Symbols | Apple platforms only (see section 1) | Follows the text weight | Match the adjacent text's weight, the symbol scale (small, medium, large) and the rendering mode |

**An undocumented set:** before extending it, sample 6–10 existing SVGs and record their
`viewBox`, live-area padding, effective stroke, caps and joins, corner radii, diagonal angle and
paint rules. The [audit script](#sample-audit-a-folder-of-svgs) records most of these for you.

**No host set (greenfield):** clean geometric strokes, 1.25 on a 16 master and 1.5 on a 24
master, structure on 0°, 45° and 90°, restrained corner rounding, open counters, and equal
optical weight across siblings.

**Direction:** use one diagonal angle across objects (pencils, arrows), and angle "cancel"
slashes the opposite way so they cross cleanly. In right-to-left layouts mirror directional icons
(back, forward, reply), but never lettering or brand marks. Media playback controls differ
between systems: Material keeps them unmirrored, other systems mirror them. Follow the host's list.

## 4. Clean SVG construction

- **Explicit `viewBox`, safe bounds.** Always set a `viewBox`. Keep every painted pixel, after
  stroke expansion and transforms, inside the canvas and the optical safe area.
- **Transparent cutouts, never opaque white shapes.** Cut holes with compound paths
  (`fill-rule="evenodd"`) or a `<mask>`, so dark and tinted surfaces show through. A white shape
  looks identical on a white background, which is why the bug ships, and shows as an opaque blob
  on dark ones. On filled icons with a slash, prefer one cutout channel (a mask) over hand-cut
  double gaps.
- **Separate masters when gaps close.** Measure openings between painted edges after stroke
  expansion: `gap_px = (centerline_distance − stroke_width) × rendered_size / viewBox_height`.
  Below about 1 px a gap fills in. Then draw a simpler 16 px master instead of shrinking a dense
  24 px one.
- **Paint with `currentColor`.** Put a colour token on the CSS `color` of the icon's slot, not on
  `fill` or `stroke`. Under forced colors (Windows contrast themes) `currentColor` follows the
  system text colour, while a hardcoded colour and `stroke: var(--token)` keep the author colour and
  can vanish (rendered in Chrome). An SVG in `<img>` cannot inherit `currentColor`: inline it, or
  use a sprite with `<use href="…">`.
- **Unique ids.** Every `<mask>`, `<clipPath>` or gradient `id` in an inline SVG is global to the
  page. Optimizers shorten ids to `a`, `b`… (both SVGO 3 and 4 do), so two inlined icons collide:
  the second one's `url(#a)` resolves to the first one's mask. Six Radix icons ship with the same
  `<mask id="a">`, and rendered side by side the second one breaks. Prefix ids per file at build
  time, and generate them per instance in components (React and Vue 3.5+ have `useId()`).
- **Keep the `viewBox` through the optimizer.** SVGO 3's default preset removes `viewBox` when
  `width` and `height` are present, so the icon stops scaling. SVGO 4 keeps it.
- **Clean standalone files.** No `<script>`, event handlers, external references, embedded
  bitmaps or hardcoded colours. Leave accessibility attributes to the consumer. Some libraries
  ship them anyway (Heroicons puts `aria-hidden="true"` on every raw SVG): do not edit vendor
  files, follow the project's wrapper.

### Sample: cutouts, ids and paint

```html
<!-- Ring with a transparent hole: one compound path, evenodd. -->
<svg viewBox="0 0 16 16" width="16" height="16" aria-hidden="true">
  <path fill="currentColor" fill-rule="evenodd"
        d="M8 1a7 7 0 1 1 0 14A7 7 0 0 1 8 1Zm0 4a3 3 0 1 0 0 6 3 3 0 0 0 0-6Z"/>
</svg>

<!-- Mask cutout with an id scoped to this icon (generate it per instance in components).
     Inside a mask, white keeps and black cuts: these are not paint colours. -->
<svg viewBox="0 0 24 24" width="24" height="24" aria-hidden="true">
  <mask id="icon-camera-off-7f3a-cut">
    <rect width="24" height="24" fill="#fff"/>
    <path d="M2 4 22 20" stroke="#000" stroke-width="4" stroke-linecap="round"/>
  </mask>
  <g mask="url(#icon-camera-off-7f3a-cut)">
    <rect x="3" y="7" width="13" height="10" rx="2" fill="currentColor"/>
    <path d="m16 10 5-3v10l-5-3Z" fill="currentColor"/>
  </g>
  <path d="M3 5 21 19" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
</svg>
```

```css
/* The token sets `color`; the SVG paints with currentColor, so forced colors still win. */
.icon { color: var(--color-icon-muted); display: inline-flex; flex: none; }
.icon svg { display: block; }            /* no inline baseline gap under the glyph */
.button:hover .icon { color: var(--color-icon-strong); }
@media (prefers-reduced-motion: reduce) { .icon-spin { animation: none; } }
```

### Sample: optimizer settings

```js
// svgo.config.mjs (SVGO 4): keep viewBox (the default since 4) and prefix ids per file.
// For SVGO 3, use { name: 'preset-default', params: { overrides: { removeViewBox: false } } }.
export default {
  plugins: ['preset-default', 'prefixIds'],
};
```

`prefixIds` derives the prefix from the file name (`panel-left_svg__a`), so ids no longer
collide between icons. The same icon inlined twice still repeats its ids: per-instance ids in the
component solve that.

## 5. Optical balance and defects

Find path defects in an enlarged render (64 px), then judge the effect at the real size (16 or
24 px) on light and dark surfaces. Light strokes on dark surfaces look heavier (irradiation).

- **Joins and corners:** shorten segments that poke into circular openings, remove doubled
  segments that form dark knots where an arrow meets an arc, ease acute turns and stubby overhangs
  that make dark corners, and space nested curves so contours never crowd.
- **Equal optical weight (squint test):** blur a row of siblings slightly (about 1–1.5 px) and
  compare. Draw solid circles and squares slightly inside the bounds so they do not outweigh open
  or triangular icons.
- **Optical centering:** asymmetric shapes (play triangles, arrows, pencils, offset badges) look
  off-centre when centred mathematically. Shift their ink inside the `viewBox`.
- **Filled (active) variants:** keep simple silhouettes solid, cut only meaningful interior marks,
  and leave enough solid body to read as filled without overpowering the outline siblings.

## 6. In the UI: slot, states, accessibility

- **Slot offset or glyph offset.** When an icon looks misaligned beside text, check the CSS slot
  first (flex alignment, `line-height`, padding, `vertical-align`; an inline SVG sits on the
  baseline). Fix the CSS when the slot is off; move the ink inside the `viewBox` only when the slot
  is centred and the glyph still looks off.
- **Hit targets** are sized apart from the glyph: at least 24×24 CSS px (WCAG 2.2, 2.5.8 Target
  Size, level AA), 44×44 pt on Apple platforms and 48×48 dp in Material for touch.
- **States:** check active and inactive (outline and filled), hover, focus and pressed, tinted
  badge surfaces, muted tokens, forced colors, and `prefers-reduced-motion` for animated icons.
- **Semantics:** `aria-hidden="true"` on decorative icons and on icons inside a labelled button or
  link. Every icon-only button gets an accessible name. A meaningful icon that stands alone gets
  `role="img"` and a name.

```html
<button type="button" class="icon-button" aria-label="Delete draft">
  <svg viewBox="0 0 24 24" width="20" height="20" aria-hidden="true">…</svg>
</button>

<a href="/settings"><svg aria-hidden="true" viewBox="0 0 24 24" width="16" height="16">…</svg> Settings</a>

<svg role="img" aria-label="Sync failed" viewBox="0 0 24 24" width="16" height="16">…</svg>
```

## 7. Honest verification

1. **Audit the markup:** missing `viewBox`, hardcoded colours, white cutouts, ids that collide,
   stroke widths that differ from the set, unsafe content. Use the script below.
2. **Look at it:** every icon beside real text at the real size on light and dark, plus a 64 px
   view for path defects, plus a squint row. Use the contact sheet below.
3. **Report honestly.** Call a result an *exact match* only when it reuses the authoritative asset
   or was compared side by side at the real size. Call any reconstruction with unverified or
   visible differences an *approximation*. Say which checks and render conditions you did not run.

### Sample: audit a folder of SVGs

```python
#!/usr/bin/env python3
"""Record an icon set's conventions and flag markup defects.

Usage: python3 audit_svg.py <dir> [--use-size 16]
Only reads files. For SVGs from an untrusted source, parse with defusedxml instead of xml.etree.
"""
import re
import sys
from collections import Counter
from pathlib import Path
import xml.etree.ElementTree as ET

SAFE_PAINT = re.compile(r"^(none|currentcolor|inherit|transparent|context-(fill|stroke)|var\(--.+\)|url\(#[\w-]+\))$", re.I)
WHITE = re.compile(r"^(#fff|#ffffff|white|rgb\(\s*255\s*,\s*255\s*,\s*255\s*\))$", re.I)
UNSAFE_TAGS = {"script", "foreignObject", "image", "iframe", "embed", "object"}
CONSUMER_ATTRS = {"aria-hidden", "aria-label", "role", "focusable", "tabindex"}


def local(tag):
    return tag.rsplit("}", 1)[-1]


def paints(el):
    """(property, value) for fill and stroke, from attributes and from a style attribute."""
    for prop in ("fill", "stroke"):
        if prop in el.attrib:
            yield prop, el.attrib[prop].strip()
    for decl in el.attrib.get("style", "").split(";"):
        key, _, value = decl.partition(":")
        if key.strip() in ("fill", "stroke"):
            yield key.strip(), value.strip()


def audit_file(path):
    issues = []
    facts = {"stroke-width": set(), "caps": set(), "joins": set(), "opacity": set(), "ids": set()}
    try:
        root = ET.parse(path).getroot()
    except ET.ParseError as err:
        return [f"not parseable: {err}"], facts, None
    if "viewBox" not in root.attrib:
        issues.append("missing viewBox")
    # Inside <mask> and <clipPath>, colours are luminance or ignored, not paint.
    masked = {id(e) for m in root.iter() if local(m.tag) in ("mask", "clipPath") for e in m.iter()}
    for el in root.iter():
        tag = local(el.tag)
        if tag in UNSAFE_TAGS:
            issues.append(f"<{tag}> element")
        for name, value in el.attrib.items():
            n = local(name)
            if n.lower().startswith("on"):
                issues.append(f"event handler {n}")
            if n == "href" and not value.startswith("#"):
                issues.append("external reference")
            if el is root and n in CONSUMER_ATTRS:
                issues.append(f"{n} on the root")
        if "id" in el.attrib:
            facts["ids"].add(el.attrib["id"])
        if id(el) not in masked:
            for prop, value in paints(el):
                if WHITE.match(value):
                    issues.append(f"white {prop}: opaque cutout?")
                elif not SAFE_PAINT.match(value):
                    issues.append(f"hardcoded {prop}")
        for attr, key in (("stroke-width", "stroke-width"), ("stroke-linecap", "caps"), ("stroke-linejoin", "joins")):
            if attr in el.attrib:
                facts[key].add(el.attrib[attr])
        for attr in ("opacity", "fill-opacity"):
            if attr in el.attrib:
                facts["opacity"].add(f"{attr}={el.attrib[attr]}")
    return issues, facts, root.attrib.get("viewBox")


def main():
    folder = Path(sys.argv[1])
    use_size = float(sys.argv[sys.argv.index("--use-size") + 1]) if "--use-size" in sys.argv else 16.0
    files = sorted(folder.rglob("*.svg"))
    stats = {k: Counter() for k in ("viewBox", "stroke-width", "caps", "joins", "opacity", "ids", "issues")}
    for f in files:
        issues, facts, viewbox = audit_file(f)
        stats["viewBox"][viewbox] += 1
        for key in ("stroke-width", "caps", "joins", "opacity", "ids"):
            stats[key].update(facts[key])
        stats["issues"].update(issues)
        for issue in issues:
            print(f"{f.relative_to(folder)}: {issue}")
    print(f"\n{folder}: {len(files)} files")
    for key in ("viewBox", "stroke-width", "caps", "joins", "opacity"):
        print(f"  {key}: {dict(stats[key].most_common(5)) or 'none'}")
    shared = {i: n for i, n in stats["ids"].items() if n > 1}
    print(f"  ids used by more than one file (collide when inlined together): {shared or 'none'}")
    viewbox = stats["viewBox"].most_common(1)[0][0] if files else None
    if viewbox and stats["stroke-width"]:
        height = float(viewbox.split()[3])
        width = float(stats["stroke-width"].most_common(1)[0][0])
        print(f"  effective stroke at {use_size:g}px: {width * use_size / height:.2f}px")
    print(f"  issues: {dict(stats['issues'].most_common(8)) or 'none'}")


if __name__ == "__main__":
    main()
```

On the real libraries it reports what section 3 lists: Lucide 1.33 px at 16 px with no issues,
`aria-hidden on the root` for every Heroicons file, and `{'a': 6}` shared ids for Radix.

### Sample: contact sheet on light and dark

```python
#!/usr/bin/env python3
"""Build an HTML contact sheet: each icon beside text at 16, 24 and 64 px, light and dark,
plus a blurred squint row. Usage: python3 contact_sheet.py <dir> <label> > sheet.html
Ids are prefixed per instance, so the sheet itself cannot cause collisions."""
import html
import re
import sys
from pathlib import Path

SIZES = (16, 24, 64)


def inline(svg_text, size, prefix):
    svg = re.sub(r"<\?xml.*?\?>|<!--.*?-->", "", svg_text, flags=re.S).strip()
    for ident in set(re.findall(r'\bid="([^"]+)"', svg)):
        new = f"{prefix}-{ident}"
        svg = svg.replace(f'id="{ident}"', f'id="{new}"').replace(f"#{ident})", f"#{new})").replace(f'"#{ident}"', f'"#{new}"')
    root = re.match(r"<svg\b[^>]*>", svg)  # resize the root only, never a child <rect>
    if not root:
        raise SystemExit("not an <svg> file")
    tag = re.sub(r'\s(width|height)="[^"]*"', "", root.group(0))
    tag = tag.replace("<svg", f'<svg width="{size}" height="{size}" aria-hidden="true"', 1)
    return tag + svg[root.end():]


def main():
    folder, label = Path(sys.argv[1]), html.escape(sys.argv[2])
    icons = [(p.stem, p.read_text(encoding="utf-8")) for p in sorted(folder.glob("*.svg"))]
    panels = []
    for theme in ("light", "dark"):
        rows = []
        for size in (*SIZES, "squint"):
            px = 24 if size == "squint" else size
            cells = "".join(
                f'<span class="cell">{inline(text, px, f"{theme}-{size}-{n}")}<span>{label}</span></span>'
                for n, (name, text) in enumerate(icons))
            rows.append(f'<div class="row {"squint" if size == "squint" else ""}"><b>{size}</b>{cells}</div>')
        panels.append(f'<section class="{theme}">{"".join(rows)}</section>')
    print(f"""<!doctype html><meta charset="utf-8"><title>icons</title><style>
body{{margin:0;font:14px/1.4 system-ui,sans-serif}} section{{padding:12px 16px}}
.light{{background:#fff;color:#1b1b1f}} .dark{{background:#16181d;color:#e6e6e9}}
.row{{display:flex;flex-wrap:wrap;align-items:center;gap:20px;margin:8px 0}}
.row b{{width:56px;font-weight:500;opacity:.6}} .cell{{display:inline-flex;align-items:center;gap:6px}}
.squint svg{{filter:blur(1.25px)}}
</style>{"".join(panels)}""")


if __name__ == "__main__":
    main()
```

Render it in any browser, or headless, for example:

```bash
python3 contact_sheet.py ./icons "Label" > /tmp/sheet.html
# --channel chrome uses the installed Chrome; without it, run `npx playwright install chromium` first
npx playwright screenshot --channel chrome --full-page file:///tmp/sheet.html /tmp/sheet.png
# or: chrome --headless=new --screenshot=/tmp/sheet.png --window-size=1200,900 file:///tmp/sheet.html
```

Look at the image yourself: the script proves nothing about how the icons read.

Check forced colors too: in Chrome DevTools, Rendering → "Emulate CSS media feature
forced-colors: active", or `page.emulateMedia({ forcedColors: 'active' })` in Playwright.

## Feedback

If you are an agent using this skill: when you finish, tell the user about anything in it that was
wrong, outdated, unclear or missing for the task you did. Include library conventions that differed
(with the library and version), rendering results that contradicted a rule, steps that failed,
gotchas you hit that are not listed, and samples you had to change. Name the section and suggest
the fix, so the skill can be improved.

If the project you work in is opted in to AIPM, hand each point in as AIPM feedback when you meet
it, rather than saving it for the end: `feedback_add` (or `aipm feedback add` without the tools),
about `skill`, name `product-icons`, version this skill's `metadata.version`, and the section as the
component. Describe it without the project's names, addresses or data, so it makes sense without
that project. When you finish, name the codes you got (F1, F2, …) to the user. Do not opt a project
in to AIPM for this; without AIPM, tell the user as above.
