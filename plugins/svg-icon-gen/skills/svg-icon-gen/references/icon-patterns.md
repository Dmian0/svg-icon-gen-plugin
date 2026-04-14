# Icon Pattern Reference Library

This library teaches geometric construction logic for SVG icons. Study these patterns to understand HOW icons are geometrically built — shapes, proportions, path strategies, and spatial relationships. Then generate ANY icon from scratch.

**Never copy paths verbatim.** Every icon must be reconstructed for its specific context (style, size, stroke weight, corner radius, UI feel).

All patterns use 24×24 viewBox as reference. Scale proportionally for other sizes.

---

## How to Use This File

Each pattern describes:
1. **What it looks like** — the visual concept
2. **Geometric logic** — what shapes compose it and how they relate spatially
3. **Construction approach** — how to build the `d` attribute step by step
4. **Style notes** — how outline vs filled vs duotone differ for this icon

Learn the LOGIC, then build fresh paths that match the user's specific style context.

---

## 1. Navigation & Arrows (~10 patterns)

### Arrow (any direction)
**Logic**: A shaft line + a chevron tip at one end.
- Shaft: straight line along the axis of travel, centered on the perpendicular axis
- Tip: two diagonal lines meeting at the shaft endpoint, forming a "V"
- Arrow length is typically 60-70% of viewBox width
- Tip angle: 90° open angle is standard, sharper = more aggressive

**Filled variant**: Shaft becomes a rect, tip becomes a triangle. Or merge into a single polygon.

### Chevron (any direction)
**Logic**: Just the V-shaped tip, no shaft. A single polyline of two connected segments.
- The bend point sits at the center of travel direction
- Standard span: 40-50% of viewBox on the perpendicular axis
- Thinner chevrons = more elegant, wider = more tappable

### Double Chevron
**Logic**: Two chevrons stacked along the travel axis, separated by ~4px.

### Home
**Logic**: Triangle roof (top half) + rectangle body (bottom half), optionally with a door.
- Roof: isoceles triangle, peak at top-center (~y=4), base at ~y=12, spans ~x=3 to x=21
- Body: rectangle from ~y=12 to ~y=20, narrower than roof base by ~2px each side
- Door: small centered rectangle in lower body, ~30% of body width
- Chimney (optional): small rectangle on one side of roof

**Filled variant**: Single merged path combining roof triangle + body rect.

### Menu / Hamburger
**Logic**: Three horizontal parallel lines, evenly spaced.
- Lines span ~x=4 to x=20 (66% of viewBox)
- Vertical positions: y=6, y=12, y=18 (or y=7, y=12, y=17 for tighter spacing)
- All same length for standard menu; middle shorter = "filter" variant

### Close / X
**Logic**: Two diagonal lines crossing at center.
- Line 1: top-left to bottom-right (~6,6 to ~18,18)
- Line 2: top-right to bottom-left (~18,6 to ~6,18)
- Padding from edges: ~25% of viewBox

### Back Arrow / Return
**Logic**: Left-pointing arrow with a curved tail looping back.
- Arrow tip points left at vertical center
- Shaft curves up and to the right in a U-shape
- Construction: `M tip L shaft-start A curve-radius shaft-end`

### External Link
**Logic**: Square with top-right corner open + arrow pointing out from that corner.
- Square: rounded rect occupying lower-left 60% of viewBox
- Arrow: diagonal line from center toward top-right, with small arrowhead
- Gap: the square's top-right corner is open where the arrow exits

---

## 2. Actions & State (~12 patterns)

### Checkmark / Check
**Logic**: Two connected lines forming a "V" rotated to look like ✓.
- Short segment: descends from upper-left to the bottom vertex
- Long segment: ascends from vertex to upper-right
- Proportions: short segment ~40% length of long segment
- Vertex typically at ~(7, 13), start at ~(5, 11), end at ~(18, 5)

### Plus / Add
**Logic**: Two perpendicular lines crossing at center, forming +.
- Horizontal: y=12, spanning ~x=5 to x=19
- Vertical: x=12, spanning ~y=5 to y=19
- Both same length for visual balance

**Filled variant**: Two rounded rects overlapping at center.

### Minus / Remove
**Logic**: Single horizontal line at center.
- y=12, spanning ~x=5 to x=19

### Search / Magnifying Glass
**Logic**: Circle (the lens) + diagonal line (the handle) extending from bottom-right of circle.
- Circle: center at ~(11, 11), radius ~6-7px
- Handle: line from circle edge at ~45° angle toward bottom-right corner, length ~5px
- Handle attaches tangent to circle, not overlapping

**Filled variant**: Filled circle with cutout for glass + thick handle rect.

### Edit / Pencil
**Logic**: Diagonal rectangle (pencil body) + triangle (tip) + small line (eraser).
- Pencil body: rotated rect at ~45°, from upper-right to lower-left area
- Tip: triangle point at lower-left, connects to body
- Construction: easiest as a single path tracing the pencil silhouette
- Typically spans from ~(4,20) at tip to ~(20,4) at eraser end

### Trash / Delete
**Logic**: Trapezoid body (can) + horizontal line with small bumps (lid) + vertical lines inside (slots).
- Lid: horizontal line at ~y=6, spanning wider than the body, with small center bump (handle)
- Body: trapezoid narrowing toward bottom, from ~y=8 to ~y=20
- Interior lines: 2-3 vertical lines inside body suggesting slots
- Bottom corners: slightly rounded

### Copy / Duplicate
**Logic**: Two overlapping rectangles, offset diagonally.
- Back rect: positioned slightly upper-left
- Front rect: positioned slightly lower-right, overlapping ~60%
- Offset: typically 2-3px in both x and y

### Download
**Logic**: Downward arrow + horizontal line (surface/tray) at bottom.
- Arrow: pointing down, centered, upper 60% of icon
- Tray: horizontal line or shallow U-shape at bottom ~y=19-20
- Arrow tip at ~y=16, above the tray line

### Upload
**Logic**: Same as download but arrow points up.

### Refresh / Reload
**Logic**: Circular arrow — an arc that almost completes a circle, with an arrowhead at one end.
- Arc: ~300° of a circle centered at (12,12), radius ~7
- Gap in the arc where the arrowhead sits
- Arrowhead: small triangle at the arc endpoint
- Two-arrow variant (↻): two arcs, each ~160°, with arrowheads on opposite ends

### Eye / Visibility
**Logic**: Almond/eye shape (two arcs meeting at points) + circle pupil in center.
- Eye shape: two symmetric arcs, pointed at left (x=2) and right (x=22), bulging at center
- Pupil: circle at center, radius ~3
- Eye height: ~40% of viewBox

**Eye-off variant**: Same eye + diagonal line crossing through it.

### Lock
**Logic**: Rounded rectangle body (bottom 55%) + U-shaped shackle (top 45%).
- Body: rounded rect from ~y=11 to ~y=20, spanning ~x=5 to x=19
- Shackle: U-shape (arc) from body top upward, narrower than body
- Keyhole (optional): small circle + triangle inside body center

**Unlock variant**: Shackle's left side detached/lifted.

---

## 3. User & People (~6 patterns)

### User / Person
**Logic**: Circle (head) + trapezoid/arc (body/shoulders).
- Head: circle at upper center, ~radius 4, center at ~(12, 8)
- Body: wide arc or trapezoid below, from ~y=14 to y=22, spanning ~x=4 to x=20
- Gap between head and body: ~2px

### Users / Group
**Logic**: Two or three User icons overlapping horizontally.
- Primary user: centered or slightly right
- Secondary user(s): offset left, slightly smaller or partially hidden behind primary
- Overlap: ~30-40% horizontal overlap

### User Plus
**Logic**: User icon + small plus symbol at bottom-right or top-right.

### Avatar / Profile Circle
**Logic**: User icon contained within a circle.
- Outer circle: full viewBox with padding
- Person silhouette: smaller inside, clipped to circle

---

## 4. Communication (~6 patterns)

### Chat / Message Bubble
**Logic**: Rounded rectangle + small triangle tail at bottom-left.
- Bubble: rounded rect from ~y=4 to ~y=16, spanning most of width
- Tail: small triangle pointing down-left from bottom-left area of bubble
- Interior dots (optional): three small circles horizontally centered for "typing"

### Mail / Email
**Logic**: Rectangle (envelope body) + V-shape inside (flap/fold lines).
- Envelope: horizontal rect, ~y=5 to ~y=19
- V-lines: from top-left and top-right corners, meeting at center (~12, 13)
- These lines suggest the envelope flap

### Phone
**Logic**: Classic phone receiver — curved shape.
- Old-style: two circles (earpiece, mouthpiece) connected by a curved bar
- Modern approach: single curved path resembling a handset rotated at ~135°

### Bell / Notification
**Logic**: Bell shape (dome + opening) + small clapper/ball at bottom.
- Dome: arc or parabola from ~(6,5) to (18,5) curving down to ~(5,17) and (19,17)
- Opening: horizontal line at bottom of dome, slightly wider than dome base
- Clapper: small circle centered below the opening
- Notification dot (variant): small filled circle at top-right

### Send / Paper Plane
**Logic**: Triangle/arrow shape pointing right, suggesting a folded paper airplane.
- Main triangle: elongated, pointing right
- Fold line: line from the right tip back toward the left, dividing the triangle
- Typically constructed as two triangles sharing the right point

### Microphone
**Logic**: Rounded rectangle or capsule (mic head) + vertical line (stem) + arc at bottom (base).
- Head: capsule shape, upper 50% of viewBox, centered horizontally
- Stem: vertical line from bottom of head to ~y=19
- Base: small horizontal line or arc at bottom of stem

---

## 5. Media & Files (~8 patterns)

### Image / Photo
**Logic**: Rectangle frame + mountain/landscape shapes inside + circle sun.
- Frame: rounded rect, full icon area with padding
- Mountains: one or two triangles in lower portion
- Sun: small circle in upper portion

### Camera
**Logic**: Rounded rectangle body + circle lens + small trapezoid bump on top.
- Body: main rounded rect, ~y=8 to ~y=19
- Lens: circle centered in body, radius ~4
- Top bump: small trapezoid centered on top edge (flash/viewfinder)

### Play
**Logic**: Triangle pointing right, centered in viewBox.
- Three points: left-center-top (~8, 5), left-center-bottom (~8, 19), right-center (~19, 12)
- **Optical adjustment**: shift triangle ~1px right of mathematical center — triangles look left-heavy when perfectly centered
- Often enclosed in a circle for "play button" variant

### Pause
**Logic**: Two vertical parallel rectangles.
- Left bar: ~x=7 to x=10, full height with padding
- Right bar: ~x=14 to x=17, same dimensions
- Equal width, equal spacing

### Music Note
**Logic**: Oval note head + vertical stem + optional flag.
- Note head: small oval at bottom, tilted ~30°
- Stem: vertical line from note head going up
- Flag: curved line from top of stem curving right and down (eighth note)
- Double note: two notes connected by horizontal beam at top

### File / Document
**Logic**: Rectangle with folded corner at top-right.
- Main rect: full icon area with padding
- Folded corner: triangle at top-right, creating the "dog ear" effect
- Interior lines (optional): horizontal lines suggesting text

### Folder
**Logic**: Rectangle body with a tab on top-left.
- Body: rounded rect from ~y=8 to ~y=20
- Tab: smaller rect or trapezoid on top-left of body, extending up ~3px
- Tab is ~40% of folder width

### Clipboard
**Logic**: Rounded rectangle (board) + small rectangle at top center (clip).
- Board: main rect with padding
- Clip: small centered rect overlapping the top edge
- Interior lines (optional): text suggestion lines

---

## 6. Commerce & Finance (~7 patterns)

### Cart / Shopping Cart
**Logic**: Cart body (angled line or basket shape) + two circles (wheels) + handle line.
- Handle: line from upper-left extending right
- Body: trapezoid or angled line forming the basket
- Wheels: two small circles at bottom, at left-third and right-third positions
- Items (optional): small shapes inside the basket

### Bag / Shopping Bag
**Logic**: Trapezoid body (wider at top) + two curved handles.
- Body: trapezoid from ~y=8 to ~y=21, wider at top
- Handles: two small arcs at top, forming U-shapes for carrying

### Credit Card
**Logic**: Rounded rectangle with horizontal stripe in upper portion.
- Card: rounded rect, landscape orientation (~y=5 to ~y=19)
- Stripe: filled horizontal band at ~y=9 to ~y=12 (magnetic strip)
- Optional: small rectangle in lower-left for chip

### Dollar/Currency
**Logic**: "S" shape with two short vertical lines through top and bottom.
- S-curve: centered, spanning ~60% of viewBox height
- Vertical ticks: short lines extending above and below the S
- Alternative: just the S-curve within a circle

### Tag / Price Tag
**Logic**: Pentagon-like shape (rectangle with pointed left end) + small circle (hole).
- Body: horizontal shape, right side is rectangular, left side comes to a point
- Hole: small circle near the pointed end
- Often rotated 45° for a diamond-like orientation

### Receipt
**Logic**: Tall rectangle with zigzag bottom edge.
- Body: narrow tall rectangle
- Bottom: zigzag/wave pattern simulating a torn receipt edge
- Interior: horizontal lines for text

### Wallet
**Logic**: Rounded rectangle with a clasp or fold line.
- Body: horizontal rounded rect
- Inner flap: arc or line suggesting the fold
- Snap/clasp: small circle or bump on the right edge

---

## 7. Interface & Layout (~8 patterns)

### Settings / Gear
**Logic**: Circle center + teeth around the perimeter.
- Inner circle: at center, radius ~4
- Teeth: 6-8 bumps evenly spaced around a larger circle, radius ~9
- Each tooth: small rectangle or trapezoid pointing outward
- Construction: often easier as a single complex path tracing the entire gear outline

### Grid
**Logic**: 2×2 or 3×3 array of squares/rectangles with gaps.
- Squares: evenly spaced with consistent gaps (~2px)
- 2×2: four squares, each ~8×8, total ~18×18 with gaps
- 3×3: nine squares, each ~5×5

### List
**Logic**: Three horizontal lines with optional bullet dots.
- Lines: horizontal, evenly spaced vertically, left-aligned
- Bullets (optional): small circles or squares at left of each line
- Lines span ~60-70% of width if bullets are present

### Filter / Funnel
**Logic**: Inverted triangle / funnel shape.
- Wide top: horizontal line spanning ~x=3 to x=21
- Narrows to center point at ~y=14-16
- Optional stem: vertical line from narrow point downward

### Slider / Adjustments
**Logic**: Horizontal lines with circular handles at different positions.
- Three horizontal lines, evenly spaced
- Each has a small circle (handle) at a different x-position
- Suggests adjustable parameters

### Toggle
**Logic**: Rounded capsule (pill shape) with a circle inside.
- Capsule: horizontal rounded rect (border-radius = 50% of height)
- Circle: positioned at left (off) or right (on) end
- Size: circle diameter equals capsule height minus padding

### Calendar
**Logic**: Rectangle body + two small vertical lines at top (ring hooks) + grid inside.
- Body: rounded rect from ~y=5 to ~y=21
- Hooks: two short vertical lines at ~x=8 and x=16, extending above the body top
- Grid: horizontal line dividing header from body, small squares or dots in body area
- Header: top portion slightly different (thicker line or filled band)

### Clock
**Logic**: Circle + two lines from center (hour and minute hands).
- Circle: centered, radius ~9-10
- Hour hand: shorter line from center, pointing to ~10 o'clock position
- Minute hand: longer line from center, pointing to ~12 o'clock position
- Small dot at center (optional)

---

## 8. Data & Charts (~5 patterns)

### Bar Chart
**Logic**: 3-4 vertical rectangles of different heights + horizontal baseline.
- Baseline: horizontal line at bottom
- Bars: vertical rects rising from baseline, different heights, evenly spaced
- Typical heights: ascending or mixed pattern for visual interest

### Line Chart / Trending Up
**Logic**: Polyline with 3-4 points trending upward + optional axes.
- Line: zigzag path generally going up-right
- Points: the vertices of the polyline (optional small circles)
- Axes: vertical line (left) + horizontal line (bottom)

### Pie Chart
**Logic**: Circle with 2-3 radial lines dividing it into segments.
- Circle: centered, radius ~9
- Divisions: lines from center to circle edge at different angles
- One segment often slightly offset (exploded slice)

### Activity / Pulse
**Logic**: Horizontal line with a heartbeat-style spike in the middle.
- Flat line at y=12 on both sides
- Center section: sharp up-down-up pattern (EKG style)
- Construction: `M left H pre-spike L peak-up L valley L peak2 H right`

### Dashboard / Gauge
**Logic**: Half circle (speedometer) + needle line from center.
- Arc: semi-circle, open at bottom
- Needle: line from center point to somewhere on the arc
- Tick marks: small lines at regular intervals along the arc

---

## 9. Misc & Objects (~8 patterns)

### Star
**Logic**: 5-pointed star.
- 5 outer points and 5 inner points, alternating on two concentric circles
- Outer radius: ~10, inner radius: ~4-5
- Points at 72° intervals, starting from top (270° or -90°)
- Construction: 10 points connected in sequence with `L` commands

### Heart
**Logic**: Two arcs meeting at a bottom point.
- Top: two arcs curving outward from the center-top, forming the two bumps
- Bottom: both arcs converge to a point at bottom-center
- Center dip at top: the V between the two bumps
- Construction: `M center-top C left-bump L bottom-point C right-bump Z`

### Lightning Bolt
**Logic**: Zigzag polygon suggesting a lightning shape.
- Starts upper-right, zags to center, then continues to lower-left
- Typically 5-6 points forming the jagged shape
- Sharp angles, no curves

### Globe / World
**Logic**: Circle + curved vertical line (meridian) + curved horizontal line (equator) + optional second meridian.
- Circle: full outline
- Equator: curved line across the middle
- Meridian: curved vertical line, bowing slightly
- Creates the illusion of a sphere with latitude/longitude lines

### Pin / Location
**Logic**: Inverted teardrop shape (circle top + pointed bottom).
- Upper part: circle, center at ~(12, 10), radius ~5-6
- Lower part: two lines from circle sides meeting at a point at ~(12, 21)
- Inner circle (optional): smaller circle inside for the "hole"

### Sun
**Logic**: Central circle + radiating lines (rays).
- Circle: center at (12,12), radius ~4
- Rays: 8 short lines evenly spaced around the circle, extending outward ~3px each
- Rays at 0°, 45°, 90°, 135°, 180°, 225°, 270°, 315°

### Moon
**Logic**: Crescent shape — circle with a smaller circle "subtracted" from one side.
- Main circle: full circle
- Cutout: overlapping circle offset to one side, creating the crescent
- Construction: two arc commands creating the crescent outline

### Key
**Logic**: Circle (bow/handle) + elongated rectangle (blade) + small notches.
- Bow: circle at one end, radius ~4
- Blade: horizontal rect extending from circle, ~60% of icon width
- Notches: 1-2 small rectangular cuts on the blade's bottom edge

---

## 10. Construction Techniques

### Building Complex Icons from Primitives
Every icon is made of basic shapes combined:
- **Circle**: `M cx-r cy A r r 0 1 0 cx+r cy A r r 0 1 0 cx-r cy Z`
- **Rounded rect**: Four lines + four corner arcs
- **Triangle**: Three `L` commands + `Z`
- **Arc/curve**: `A` for circular, `C` for organic curves

### Balancing Visual Weight
- Simple icons (checkmark, plus) should use thicker strokes or larger proportions to match the weight of complex icons (gear, calendar)
- Small details get lost — if an icon has fine details AND is part of a set with simpler icons, simplify to match
- Test: squint at the set — all icons should look equally "dark/heavy"

### The 80% Rule
Icon content should fill roughly 80% of the viewBox. The remaining 20% is breathing room:
- ~10% padding on each side minimum
- Some icons naturally fill more (square icons like grid, calendar)
- Some naturally fill less (tall thin icons like pencil) — that's OK, just don't let them feel cramped or lost

### Optical Centering
Mathematical center ≠ visual center for some shapes:
- **Triangles** (play button): shift ~1px in the direction they point
- **Icons with a stem** (search magnifier): the visual center is the glass, not the geometric center of glass+handle
- **Asymmetric icons**: center the visual "mass", not the bounding box

### Stroke vs Fill Decision
- Stroke icons are lighter, more refined, take less visual space
- Filled icons are heavier, more visible, better for small sizes and mobile
- At 16px and below, filled icons survive better than stroke icons
- At 32px and above, stroke icons look more elegant

### Combining Paths
When an icon needs multiple elements (e.g., magnifying glass = circle + line):
- **Outline style**: Can be separate elements (`<circle>` + `<line>`) or one `<path>`
- **Filled style**: Often needs to be a single path with `fill-rule="evenodd"` to create holes
- Single `<path>` is generally preferred for cleanliness, but multiple elements are fine when simpler

---

## 11. Logo & Letterform Patterns

These patterns are essential for converting logos and stylized text to SVG. Unlike UI icons which can be generic, logos require precision and fidelity.

### Diagonal Stroke with Rounded Caps (Capsule End)
**Logic**: A thick diagonal line where each end is a semicircle, creating a capsule/pill shape.
- Think of it as a rectangle rotated at an angle, with semicircular arcs at both ends
- The "stroke" is actually a filled path tracing the outline of this thick shape

**Construction approach**:
1. Define the center-line of the stroke (e.g., from point A to point B)
2. Calculate the perpendicular offset for the stroke width (half the desired width on each side)
3. At each end, add a semicircular arc (`A`) to create the rounded cap

**Example — a diagonal stroke from top-center to bottom-left with rounded ends:**
```
Stroke centerline: (12, 3) to (5, 21)
Stroke half-width: 2 units
Perpendicular offsets create 4 corner points

Path:
M (left side of top end)
A (semicircular cap at top — half circle connecting left to right side of top)
L (right side of bottom end)
A (semicircular cap at bottom — half circle connecting right to left side of bottom)
Z
```

The arc command for a semicircular cap: `A halfWidth halfWidth 0 0 1 endX endY`
- `rx` and `ry` = half the stroke width
- `large-arc-flag` = 0 (small arc for semicircle)
- `sweep-flag` = 1 or 0 depending on direction

### Stylized Letter A (Inverted V)
**Logic**: Two thick diagonal strokes forming an A-shape without a crossbar. Each stroke is a filled shape (not a thin line — they have visible width).

**IMPORTANT — The top junction varies by logo. Do NOT assume it's always a sharp needle-point. Observe the actual image carefully.** Common top junction types:

**Type 1 — Overlapping cross:** Each stroke maintains its full width through the junction zone. One stroke passes in front of the other. The top ends of each stroke extend slightly past the crossing point, and each stroke has its own rounded or flat cap at the top. This is very common in modern logos.
- Construction: Two completely independent paths. Each is a full diagonal bar (top cap → left edge → bottom cap → right edge → close). They simply overlap, with SVG document order controlling which is in front.

**Type 2 — Shared sharp peak:** Both strokes taper and meet at a single sharp point at the top. The strokes share the peak vertex.
- Construction: Each stroke path starts from the peak point, with two lines going outward at the stroke width, then down to the bottom cap.

**Type 3 — Blunt/rounded top:** The strokes meet at the top but the vertex is softened with a small arc or rounded corner instead of a sharp point.
- Construction: Like Type 2 but replace the peak vertex with a small arc command.

**How to determine which type:**
- Look at the very top of the logo in the image
- Can you see the TOP END of each individual stroke? → Type 1 (overlapping cross)
- Does it come to a single fine point? → Type 2 (sharp peak)
- Is the top blunted or smoothed? → Type 3 (rounded top)

**Construction for Type 1 (most common in modern logos):**
1. Define the centerline of each stroke: left stroke from (topLeftX, topY) to (bottomLeftX, bottomY), right stroke from (topRightX, topY) to (bottomRightX, bottomY)
2. Each stroke is an independent filled shape — a thick bar with caps on BOTH ends (top and bottom)
3. Both ends get caps: bottom caps are usually rounded (semicircle arcs), top caps may be rounded or flat depending on the logo
4. The two paths overlap in the center zone — put the "behind" stroke first in the SVG, the "front" stroke second
5. Each stroke gets its own gradient

**Color/gradient**: Each stroke typically has its own gradient. The left stroke is often lighter, the right stroke darker, creating a 3D/depth effect at the overlap. The front stroke's gradient is usually darker to enhance the depth illusion.

### Stylized Letters V, M, W, N
**V**: Same as inverted A but flipped — peak at bottom.
**M**: Three strokes — left vertical, center V going down and back up, right vertical. Or: two A-shapes sharing the center stroke.
**W**: Two V-shapes side by side, sharing the middle stroke.
**N**: Left vertical + diagonal from top-left to bottom-right + right vertical.

Apply the same capsule-end technique to each stroke as needed.

### Overlapping Shapes with Depth
**Logic**: When two colored shapes overlap, the overlap zone needs to look intentional.
- **Separate paths, layered**: Put the "behind" shape first in the SVG, the "front" shape second. SVG renders in document order — later elements appear on top.
- **Different gradients**: Each shape gets its own `<linearGradient>` in `<defs>`. The front shape's gradient is typically darker in the overlap zone.
- **No transparency tricks needed**: Just two opaque paths, one on top of the other. The visual depth comes from the color difference and layering order.

### Monogram / Single Letter Logo
**Logic**: A single letter, stylized with custom proportions, stroke widths, and decorative elements.
- Start by identifying the letter's basic skeleton (what a simple font would look like)
- Identify the stylization: thicker strokes? rounded? angular? connected? disconnected?
- Build each stroke of the letter as its own filled shape
- Apply brand colors/gradients per stroke

---

## 12. Advanced Construction Techniques

### Rounded Caps (Capsule Terminators)
The most common technique for logo strokes. Creates a semicircular end on a thick line.

**For a horizontal stroke ending at the right:**
```
...line to the right edge center point...
A halfWidth halfWidth 0 0 1 rightEdgeX (rightEdgeY + strokeWidth)
...this arc sweeps from top-right to bottom-right...
```

**For a vertical stroke ending at the bottom:**
```
...line to the bottom edge center point...  
A halfWidth halfWidth 0 0 1 (bottomEdgeX - strokeWidth) bottomEdgeY
...this arc sweeps from right-bottom to left-bottom...
```

**For diagonal strokes:** Calculate the perpendicular direction to the stroke, then apply the arc in that perpendicular plane. The key insight: the arc radius equals half the stroke width, and the arc connects the two parallel edges at the endpoint.

### Stroke-to-Fill Conversion
When you need a thick stroke but want it as a filled shape (for gradient fills, custom caps, etc.):

1. **Find the centerline** of the desired stroke
2. **Offset both sides** by half the stroke width, perpendicular to the centerline
3. **Trace the outline**: go along one side, arc around the end cap, come back along the other side, arc around the other end cap
4. **Close the path** with `Z`

This gives you a filled `<path>` that looks like a thick stroked line but supports `fill` attributes including gradients.

### Gradient Construction for Logos
**Analyzing gradient direction from an image:**
- If the color gets darker left-to-right: `x1="0" y1="0" x2="1" y2="0"`
- If darker top-to-bottom: `x1="0" y1="0" x2="0" y2="1"`
- If darker diagonally: `x1="0" y1="0" x2="1" y2="1"`
- If the gradient follows the stroke direction, match x1/y1 to the stroke start and x2/y2 to the stroke end

**Estimating color stops:**
- Look at the lightest point — that's `offset="0%"` (or wherever it starts)
- Look at the darkest point — that's `offset="100%"` (or wherever it ends)
- If there's a mid-tone transition, add a middle stop
- Name gradients descriptively: `id="logo-left-stroke"`, `id="logo-right-stroke"`

**Multiple gradients in one SVG:**
```svg
<defs>
  <linearGradient id="stroke-left" x1="0" y1="0" x2="1" y2="1">
    <stop offset="0%" stop-color="#LIGHT_BLUE"/>
    <stop offset="100%" stop-color="#DARK_BLUE"/>
  </linearGradient>
  <linearGradient id="stroke-right" x1="0" y1="0" x2="1" y2="1">
    <stop offset="0%" stop-color="#MEDIUM_BLUE"/>
    <stop offset="100%" stop-color="#VERY_DARK_BLUE"/>
  </linearGradient>
</defs>
<path d="..." fill="url(#stroke-left)"/>  <!-- behind -->
<path d="..." fill="url(#stroke-right)"/> <!-- in front -->
```

### Precision Tips for Logo Conversion
- **Don't round aggressively**: Use at least 1 decimal place for coordinates. A point at (12.5, 7.3) is better than (13, 7) if accuracy matters.
- **Test at the target size**: If the logo will render at 14×14px, verify that details survive at that size.
- **Preserve aspect ratio**: If the original logo is not square, use a non-square viewBox (e.g., `viewBox="0 0 24 20"`).
- **Compare silhouettes**: If you squint at the original and your SVG, the outlines should match. If they don't, adjust before delivering.
