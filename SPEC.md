# Agentigram specification, version 1

Agentigram is a JSON format for diagrams that AI agents write. An agent emits one JSON object that describes boxes and arrows. The host app validates the object, lays it out and draws it as SVG in its own style.

Sections 2 to 4 define what a valid document is. Sections 5 and 6 define how the reference renderer lays out and draws a diagram, and hosts that want matching output should follow them. Section 7 describes recommended viewer behavior, and section 9 covers generating diagrams with agents.

## Contents

1. [Design goals](#1-design-goals)
2. [Document envelope](#2-document-envelope)
3. [Fields](#3-fields)
4. [Validation](#4-validation)
5. [Layout](#5-layout)
6. [Rendering](#6-rendering)
7. [Viewer behavior](#7-viewer-behavior)
8. [Security](#8-security)
9. [Generating diagrams with agents](#9-generating-diagrams-with-agents)
10. [Examples, schema and agent instructions](#10-examples-schema-and-agent-instructions)

## 1. Design goals

- **The agent describes and the host draws.** A document holds boxes and arrows as data. The host makes every visual decision, so diagrams look consistent across agents and documents carry no markup or code.
- **Two layout modes share one format.** In auto layout the host places boxes with a layered graph layout, which suits flows and pipelines. In manual layout the agent sets exact positions, sizes, paint order and arrow routes, which suits diagrams where the arrangement carries meaning.
- **Containers frame groups visually.** A container is a labeled rectangle painted behind boxes. Position shows which boxes belong to a group, and the format records no parent relationship.
- **Every label stays readable.** Hosts show full labels as hover titles and in a plain-text list, and they keep a legible minimum scale in narrow panes.
- **A revision is a complete document.** To change a diagram, the agent writes the whole diagram again. Every version validates and renders on its own.

Agentigram is written as JSON on purpose. Agents produce and repair JSON reliably, a JSON Schema can constrain model output, and every language can parse it.

## 2. Document envelope

A document is one JSON object in strict JSON, with no comments, trailing commas or code. The whole document is at most 128,000 characters, and hosts reject longer input before parsing it.

`version` must be `1` and `type` must be `"diagram"`. The `type` field lets a host carry diagrams in the same envelope as other structured blocks, such as tables or charts.

In chat, an agent puts the document in a fenced code block tagged `agentigram`:

````text
```agentigram
{"version":1,"type":"diagram","title":"Two steps","nodes":[{"id":"a","label":"Start"},{"id":"b","label":"Finish"}],"edges":[{"from":"a","to":"b"}]}
```
````

## 3. Fields

### 3.1 Document

| Field | Type | Required | Default | Rules |
|---|---|---|---|---|
| `version` | number | Yes | | Must be `1`. |
| `type` | string | Yes | | Must be `"diagram"`. |
| `title` | string | Yes | | Up to 160 characters and not blank. Stored trimmed. |
| `description` | string | No | | Up to 1,000 characters. Hosts show it under the title and ignore an empty string. |
| `layout` | string | No | `"auto"` | Either `"auto"` or `"manual"`. |
| `direction` | string | No | `"TB"` | Either `"TB"` (top to bottom) or `"LR"` (left to right). It only affects auto layout. |
| `nodes` | array | Yes | | Holds 1 to 60 nodes. |
| `edges` | array | Yes | | Holds 0 to 120 edges. The array must be present even when it's empty. |

### 3.2 Node

| Field | Type | Required | Default | Rules |
|---|---|---|---|---|
| `id` | string | Yes | | Up to 64 characters from `A-Z`, `a-z`, `0-9`, `_` and `-`, unique within the document. The ids `__proto__`, `prototype` and `constructor` are reserved. |
| `label` | string | Yes | | Plain text, up to 120 characters and not blank. Stored trimmed. |
| `kind` | string | No | `"box"` | Either `"box"` or `"container"`. A container needs manual layout and an explicit `width` and `height`. |
| `color` | string | No | `"neutral"` | One of `neutral`, `purple`, `blue`, `green` or `amber`. |
| `border` | string | No | `"solid"` | Either `solid` or `dashed`. |
| `x`, `y` | number | In manual layout | | From 0 to 10,000, giving the top-left corner in pixels. Auto layout rejects them. |
| `width` | number | For containers | `180` | From 100 to 2,000. Allowed in both layouts. |
| `height` | number | For containers | Fits the label ([5.1](#51-box-size-and-label-wrapping)) | From 48 to 2,000. Allowed in both layouts. |

### 3.3 Edge

| Field | Type | Required | Default | Rules |
|---|---|---|---|---|
| `from` | string | Yes | | The `id` of an existing node. |
| `to` | string | Yes | | The `id` of an existing node. When it equals `from`, the edge is a self-loop. |
| `label` | string | No | | Up to 80 characters and not blank. Stored trimmed. |
| `dashed` | boolean | No | `false` | Must be a JSON boolean. |
| `points` | array | No | | Manual layout only. Holds 2 to 12 `{ "x": n, "y": n }` points from 0 to 10,000, including both endpoints. The points can't all be identical. |

### 3.4 Normalization

Hosts ignore unknown fields. After validation, a host works with the normalized document: every default is filled in (`layout`, `direction`, `kind`, `color`, `border` and `dashed`), strings are trimmed and unknown fields are dropped. When a user copies a diagram, the host should copy this normalized form. An auto layout document keeps `"layout": "auto"` and its direction, and never gains computed coordinates.

## 4. Validation

Validation is all or nothing. A host runs the checks below in order, stops at the first failure and shows that message in place of the diagram. Each message names the problem precisely enough for an agent to fix it from the message alone.

A text field fails when it isn't a string, is blank after trimming, or is longer than its limit before trimming. The message for a text field reads "*Field* must be text up to *N* characters." The field names are Title (160), Description (1000), Box ID (64), Box label (120) and Arrow label (80).

### 4.1 Envelope

1. Longer than 128,000 characters: "This diagram is too large to display."
2. Not valid JSON: "The diagram contains incomplete or invalid JSON." The word "incomplete" covers a reply that is still streaming in.
3. Not an object: "Diagram data must be an object."
4. `version` isn't `1`: "This diagram version is not supported yet."
5. `type` isn't `"diagram"`: "This block type is not supported yet."
6. `title` fails the text rule, then `description` if it's present and not empty.

### 4.2 Document

1. "Diagram layout must be auto or manual."
2. "Diagram direction must be TB or LR."
3. `nodes` isn't an array of 1 to 60 items: "Diagrams need 1 to 60 boxes."
4. `edges` is missing or isn't an array of at most 120 items: "Diagrams support up to 120 arrows."

### 4.3 Each node, in array order

1. Not an object: "Each diagram box must be an object."
2. `id` fails the text rule.
3. `id` has other characters, is reserved or repeats an earlier id: "Box IDs must be unique letters, numbers, underscores or hyphens."
4. "Box kind must be box or container."
5. A container in auto layout: "Containers require manual layout with explicit positions and sizes."
6. "Choose a supported box color."
7. "Box border must be solid or dashed."
8. `x` or `y` present in auto layout: "Use manual layout for explicit box positions."
9. `label` fails the text rule.
10. In manual layout, `x` or `y` is missing or out of range: "Box x must be a number from 0 to 10000." (or "Box y")
11. `width` is present and out of range: "Box width must be a number from 100 to 2000."
12. `height` is present and out of range: "Box height must be a number from 48 to 2000."
13. A container with no `width`: "Container width must be a number from 100 to 2000." A container with no `height` gets "Container height must be a number from 48 to 2000."

### 4.4 Each edge, in array order

1. Not an object, or `from` or `to` isn't an existing id: "Every arrow must connect existing box IDs."
2. `dashed` is present and isn't a boolean: "Arrow dashed must be a boolean."
3. `points` in auto layout, or not an array of 2 to 12 items: "Manual arrow routes need 2 to 12 points, including both endpoints."
4. A point that isn't an object: "Arrow points need x and y."
5. A coordinate out of range: "Arrow x must be a number from 0 to 10000." (or "Arrow y")
6. Every point is identical: "An arrow route must have length."
7. `label` fails the text rule.

## 5. Layout

Units are SVG user units, which equal pixels at 100% zoom.

### 5.1 Box size and label wrapping

A box is `node.width` wide, or 180 when the node has no width. Its label wraps by an estimate of character widths, so every host computes the same sizes without measuring rendered text.

- Each line has a budget of `max(6, floor((width - 32) / 7.5))` units. A character whose code point is above U+02FF (for example CJK text or emoji) costs 2 units, and every other character costs 1.
- Words split on whitespace and fill each line in order, and the space between words costs 1 unit. A word longer than a whole line breaks mid-word.
- A box is `node.height` tall, or `max(64, lines * 18 + 28)` when the node has no height.

### 5.2 Auto layout

The reference renderer places boxes with Dagre (`@dagrejs/dagre` 3.x), a layered graph layout library.

- The graph is a multigraph, so two nodes can have several edges between them. Each edge is keyed by its array index.
- The graph options are `rankdir` set to the document's `direction`, `nodesep: 48`, `ranksep: 64`, `edgesep: 22`, `marginx: 24` and `marginy: 24`.
- Each node uses its computed width and height. Dagre returns box centers, which convert to top-left corners as `x = cx - width / 2` and `y = cy - height / 2`.
- A labeled edge reserves room for its label: `label.length * 7 + 18` wide and 26 tall, with `labelpos: "c"`. An unlabeled edge reserves no room.
- Each edge follows the route Dagre returns, and its label sits at the label position Dagre returns.

A host that uses a different layered layout engine will place boxes differently, and that output is still valid Agentigram. Manual layout positions are exact in every host.

### 5.3 Manual layout

- Each box sits exactly at its `x` and `y`.
- An edge with `points` follows them exactly. The agent places the first and last points on the borders of the boxes it connects.
- An edge without `points` between two different boxes is a straight line between their border ports. Each box's port is where the line between the two box centers crosses that box's border. When the centers coincide, the port is the middle of the top edge.
- A self-loop without `points` uses a fixed route off the right side and over the top of its box: `(x + w, y + 0.65h)`, `(x + w + 40, y + 0.65h)`, `(x + w + 40, y - 32)`, `(x + w/2, y - 32)`, `(x + w/2, y)`.
- An edge label sits at the point halfway along the route's total length.

### 5.4 Bounds and margin

Both layouts finish with the same step.

1. Collect every box corner, every route point and every label rectangle. A label rectangle is `label.length * 7 + 18` wide and 26 tall, centered on the label position.
2. If any value isn't finite, fail with "Could not arrange this diagram."
3. Let `minX = min(x) - 24` and `minY = min(y) - 24`. The canvas is `max(x) - minX + 24` wide and `max(y) - minY + 24` tall.
4. Move every box, route point and label position by `(-minX, -minY)`.

The result has a 24 pixel margin on every side. Relative positions, sizes, routes and paint order stay the same, so an agent can draw around any origin.

## 6. Rendering

### 6.1 Paint order

1. Containers, in array order.
2. Edges, in array order.
3. Boxes, in array order, so a later box paints over an earlier one.
4. Edge labels, last, so they stay readable when they cross a box.

### 6.2 Boxes

- Each box is a rectangle with a corner radius of 12, or 16 for a container. A dashed border uses `stroke-dasharray: 6 5`.
- Each box carries a `<title>` with its full label, so hovering shows text that the box has cut off.
- Label text is clipped to the box, inset 10 pixels on the sides and 8 on the top and bottom.
- Box labels are centered, 13 pixels, weight 500, in the foreground color, with 18 pixels between lines. The first baseline sits at `y + h/2 - (lines - 1) * 9 + 5`. A box shows at most `max(1, floor((h - 20) / 18))` lines, and when it cuts lines off, the last visible line ends with `…` in place of its final two characters.
- A container label is a single line at the top left, with its baseline at `(x + 16, y + 25)`, 12 pixels, weight 600, in the muted color. Boxes inside a container should start at least 50 pixels below the container's top edge to leave room for it.

### 6.3 Edges

- An edge is a path through its route points. Each interior corner is rounded with a radius of `min(10, half the previous segment, half the next segment)`, drawn as a quadratic curve with the corner point as its control point.
- The stroke uses the muted color at width 1.6 with round caps and joins and no fill. A dashed edge uses `stroke-dasharray: 6 5`.
- The arrowhead sits at the end of the path only. It's an open chevron with `viewBox="0 0 10 10"`, `refX=9`, `refY=5`, `markerWidth=7`, `markerHeight=7`, `orient="auto-start-reverse"` and the path `M 1 1 L 9 5 L 1 9`, drawn with the edge's stroke.
- An edge label sits on a rectangle filled with the background color, which hides the line behind it. The rectangle is `label.length * 7 + 18` wide, 24 tall, with a corner radius of 6. The text is 12 pixels, centered, in the muted color, with its baseline 4 pixels below the label position.

### 6.4 Colors

Each node color sets a base hue.

| Color | Base |
|---|---|
| `neutral` | `#8b8c93` |
| `purple` | `#9690cc` |
| `blue` | `#7c9dc5` |
| `green` | `#78aa99` |
| `amber` | `#c5a16d` |

A box fills with `color-mix(in srgb, base 13%, background)` and strokes with `color-mix(in srgb, base 65%, border)` at width 1.5. A container fills with `color-mix(in srgb, base 5%, background)` and strokes at width 1. Mixing each hue with the theme keeps all five colors legible in light and dark themes.

The reference theme uses these HSL values.

| Token | Dark theme | Light theme |
|---|---|---|
| Background | `hsl(40 6% 9%)` | `hsl(0 0% 100%)` |
| Foreground | `hsl(40 12% 93%)` | `hsl(45 5% 15%)` |
| Muted | `hsl(40 5% 64%)` | `hsl(33 8% 40%)` |
| Border | `hsl(40 16% 95% / 0.09)` | `hsl(38 18% 28% / 0.11)` |

## 7. Viewer behavior

These behaviors are recommended for hosts that display diagrams inline, such as in chat.

- **Header.** Show the title, with the description below it when there is one.
- **Zoom.** Zoom out divides the scale by 1.25 down to 0.1, and zoom in multiplies it by 1.25 up to 2. A button showing the current percentage resets the scale to 100%.
- **Fit width.** Set the scale to `min(1, max(0.05, (viewport width - 32) / canvas width))` and scroll to the top left.
- **Starting scale.** Start at `max(0.75, fit width scale)` until the user zooms, so narrow panes stay legible and scroll instead of shrinking the text.
- **Viewport.** Scroll the drawing inside a pane up to 520 pixels tall with 16 pixels of padding. Make the pane focusable, and let the arrow keys scroll it by 80 pixels.
- **Copy source.** Copy the normalized document as JSON indented by 2 spaces, followed by a newline.
- **Connections list.** Offer a toggle that lists every box label, marking containers, followed by every connection as "From → To: label".
- **Accessibility.** Give the SVG `role="img"` and a title in the form "*Title*. *N* boxes and *M* arrows. Open View connections for all labels." Give the scrolling pane a label that explains it scrolls and zooms.

## 8. Security

A document is data. Labels render as SVG text, so a label that looks like markup appears as literal text. The format has no fields for URLs, scripts, styles or event handlers, and drawing a diagram needs no network or filesystem access. Reserved ids keep node ids safe to use as object keys. The size, count and coordinate limits bound the cost of layout.

## 9. Generating diagrams with agents

Agentigram is built for diagrams that agents write. Four practices make generation reliable.

**Constrain output with the schema.** If your model API supports tool calls or structured output, pass [the schema](schema/agentigram.v1.schema.json) as the input schema so the model produces the right shape. Some providers support only part of JSON Schema and reject `if`, `then`, `else`, `not` or `allOf`. In that case, remove the conditional parts and let validation enforce those rules.

**Send validation errors back.** Validate every document the agent writes. When validation fails, send the message back and ask for a complete corrected document. Each message names the exact problem, so one retry usually fixes it. Limit retries to two, then show the error.

**Default to auto layout.** An agent can't see its drawing, so manual positions are where it makes mistakes like overlapping boxes. Ask for auto layout unless the user wants groups or a specific arrangement. Containers are the main reason to choose manual layout.

**Check manual layouts after layout.** A valid document can still draw an unreadable picture. After layout, check for three problems and send each warning back the same way as a validation error.

1. Two boxes that overlap, ignoring containers. Suggested message: *Boxes "A" and "B" overlap. Move one of them.*
2. An edge label rectangle (`label.length * 7 + 18` wide and 24 tall, centered on the label position) that overlaps a box. Suggested message: *Arrow label "X" covers box "Y". Add space or route the arrow with points.*
3. A label that wraps to more lines than its box shows: more than 1 line for a container, or more than `max(1, floor((height - 20) / 18))` lines for a box. Suggested message: *Label "X" is cut off. Make the box larger or shorten the label.*

## 10. Examples, schema and agent instructions

- [examples/review-flow.json](examples/review-flow.json) is a three-step flow in auto layout, left to right, with a dashed arrow back.
- [examples/request-flow.json](examples/request-flow.json) is a minimal manual layout with a container and a routed arrow.
- [examples/order-service-architecture.json](examples/order-service-architecture.json) is a grouped architecture with two containers, routed arrows and an asynchronous hop drawn dashed.
- [schema/agentigram.v1.schema.json](schema/agentigram.v1.schema.json) covers types, ranges, enums and the rules that depend on layout. Four checks need code: unique node ids, edge endpoints that reference existing ids, rejecting whitespace-only text, and rejecting a route whose points are all identical.
- [prompt/agent-instructions.md](prompt/agent-instructions.md) is text to add to the system prompt of an agent that draws diagrams.
