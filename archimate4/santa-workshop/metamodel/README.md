# Santa Operations — Linked.Archi semantic asset set

A playful extension of ArchiMate 4.0 for the North Pole: gathering children's wishes, judging them against the Nice List, making gifts in the workshop, delivering them on Christmas Eve, and learning from the thank-you notes. An invented example for trying Metamodel Studio and la-gram.

Version 0.1.0 (language version 1.0), status: draft.

- 15 concrete element types
- 1 abstract element types
- 7 relationship types
- 8 attributes
- 7 relationship rules
- 1 relationship proposal orders
- 5 viewpoints

| Asset | File | Namespace / IRI | Manifest property |
|---|---|---|---|
| Model concepts (OWL) | `santa-ops-onto.ttl` | `https://example.org/north-pole/santa-ops/onto#` | arch:modelConcepts |
| Formal rules (SHACL) | `santa-ops-shapes.ttl` | `https://example.org/north-pole/santa-ops/shapes#` | arch:formalRules |
| Concept classification (SKOS) | `santa-ops-tax.ttl` | `https://example.org/north-pole/santa-ops/tax#` | arch:conceptClassification |
| Viewpoints | `santa-ops-viewpoints.ttl` | `https://example.org/north-pole/santa-ops/viewpoints#` | arch:architectureViewpoints, arch:viewpointLibrary |
| Notation set | `santa-ops-notation.ttl` | `https://example.org/north-pole/santa-ops/notation#` | arch:notationSet |
| Metamodel manifest | `santa-ops-metamodel.ttl` | `https://example.org/north-pole/santa-ops/metamodel#SantaOps` | (entry point) |

## Publishing

Serve each document at its namespace without the fragment (for example `https://example.org/north-pole/santa-ops/onto`),
with content negotiation for `text/turtle`, as meta.linked.archi does for the published languages.

## Using it in la-gram

Published at its IRIs, the set loads in la-gram by its metamodel IRI
(`https://example.org/north-pole/santa-ops/metamodel#SantaOps`). Before that, upload this folder: in la-gram, choose
*Metamodels › Upload metamodel or asset files…*, then *Choose folder…*. la-gram reads every document in the
folder before it loads any, so their order does not matter.

## Using it with linked-archi-apm

```bash
la-profile derive santa-ops --metamodel santa-ops-metamodel.ttl --notation santa -o profiles/santa-ops.yaml
la-validate run --data model.trig --shapes santa-ops-shapes.ttl
```

The editable source is `santa-ops.studio.json`: open it in Linked.Archi Metamodel Studio to change the metamodel and regenerate these files.
