# Agentigram

A JSON format for diagrams that AI agents write.

## The problem

When an agent explains a system, a diagram often says it faster than a page of prose. To get one, the agent needs a format it can write correctly on the first try, and your app needs output it can check and draw in its own style.

## The fix

Agentigram describes a diagram as data: boxes, arrows between them and, when the arrangement matters, exact positions. The agent writes one JSON object. Your app validates it against a small schema, lays it out and draws it. When validation fails, the error message tells the agent exactly what to fix, so it can correct itself without a person stepping in.

## Example

```json
{
  "version": 1,
  "type": "diagram",
  "title": "Review flow",
  "direction": "LR",
  "nodes": [
    { "id": "draft", "label": "Draft", "color": "purple" },
    { "id": "review", "label": "Review", "color": "blue" },
    { "id": "done", "label": "Publish", "color": "green" }
  ],
  "edges": [
    { "from": "draft", "to": "review", "label": "Submit" },
    { "from": "review", "to": "done", "label": "Approved" },
    { "from": "review", "to": "draft", "label": "Revise", "dashed": true }
  ]
}
```

A host draws it like this:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/review-flow-dark.svg">
  <img alt="Review flow: Draft, Review and Publish boxes from left to right, with Submit and Approved arrows forward and a dashed Revise arrow from Review back to Draft" src="images/review-flow-light.svg">
</picture>

Diagrams use one of two layouts. In auto layout, the default, the host places every box, as in the review flow above. In manual layout the agent sets each box's position and size, draws containers around groups and routes arrows point by point. Manual layout suits architecture diagrams where grouping carries meaning, like this one ([JSON](examples/order-service-architecture.json)):

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/order-service-architecture-dark.svg">
  <img alt="Order service architecture: a Clients container with a web app and an iOS app calling an API, inside a Cloud container where the API enqueues to a queue that triggers a worker, and both the API and the worker write to a database" src="images/order-service-architecture-light.svg">
</picture>

## What's in this repo

- [SPEC.md](SPEC.md) is the full v1 specification: the format, validation rules and messages, layout and rendering.
- [schema/agentigram.v1.schema.json](schema/agentigram.v1.schema.json) is a JSON Schema you can use for validation or pass to a model as a structured output or tool schema.
- [examples/](examples) holds three diagrams, from a simple flow to a grouped architecture.
- [prompt/agent-instructions.md](prompt/agent-instructions.md) is text to add to the system prompt of an agent that draws diagrams.

## Status

Version 1 is the format a production chat app renders today. Any change that would break a valid v1 document will ship as version 2.

## License

[MIT](LICENSE)
