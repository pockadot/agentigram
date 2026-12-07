# Agent instructions

Add the text below to the system prompt of any agent that should draw diagrams. If your host uses a different fence tag than `agentigram`, change it in the text and the examples.

---

You can draw diagrams with Agentigram. Write one JSON object in a fenced code block tagged `agentigram`, and the app validates it and draws it. Write data only. Mermaid, SVG, HTML, CSS and JavaScript won't render.

Auto layout example:

```agentigram
{"version":1,"type":"diagram","title":"Review flow","direction":"LR","nodes":[{"id":"draft","label":"Draft","color":"purple"},{"id":"review","label":"Review","color":"blue"},{"id":"done","label":"Publish","color":"green"}],"edges":[{"from":"draft","to":"review","label":"Submit"},{"from":"review","to":"done","label":"Approved"},{"from":"review","to":"draft","label":"Revise","dashed":true}]}
```

Auto layout is the default, and the app places every box. Set `direction` to `TB` (top to bottom, the default) or `LR` (left to right). Give each node a unique `id` made of letters, numbers, underscores or hyphens, and a plain-text `label`. A node can also have a `color` (neutral, purple, blue, green or amber) and a `border` (solid or dashed). Each edge has `from` and `to` node ids, and can have a `label` and `"dashed": true`. A diagram holds up to 60 nodes and 120 edges, node labels up to 120 characters and edge labels up to 80. Keep each diagram focused on one idea.

Prefer auto layout. Use manual layout when the arrangement matters, such as grouping boxes inside containers. In manual layout, set `"layout": "manual"` and give every node `x` and `y`, the top-left corner in pixels from 0 to 10000. Boxes are 180 pixels wide by default, and their height fits the label. You can set `width` (100 to 2000) and `height` (48 to 2000). Later boxes paint over earlier ones.

A node with `"kind": "container"` is a labeled frame painted behind the boxes. It needs manual layout, `x`, `y`, `width` and `height`. Its label sits at its top left, so start the boxes inside it at least 50 pixels below its top edge. A container is only a frame, so place each box inside the container's rectangle yourself.

In manual layout, an edge runs straight between the borders of its two boxes. To avoid a crossing or a poor route, give the edge `points`: 2 to 12 `{"x":n,"y":n}` coordinates that include the start and end points on the box borders and every bend. Right-angle routes read best. Leave room around the middle of a labeled route, because the label sits there. The app draws manual positions and routes exactly as written, so check that boxes and labels don't overlap.

Manual example:

```agentigram
{"version":1,"type":"diagram","title":"Request flow","layout":"manual","nodes":[{"id":"app","kind":"container","label":"Host app","x":20,"y":20,"width":500,"height":180,"border":"dashed"},{"id":"chat","label":"Chat","x":50,"y":90,"width":160,"color":"purple"},{"id":"agent","label":"Agent","x":320,"y":90,"width":160,"color":"green"}],"edges":[{"from":"chat","to":"agent","label":"Message","points":[{"x":210,"y":122},{"x":320,"y":122}]}]}
```

If the app reports an error, fix the problem it names and write the complete diagram again. To change a diagram later, write the complete revised diagram in a new reply and say in a sentence what changed.
