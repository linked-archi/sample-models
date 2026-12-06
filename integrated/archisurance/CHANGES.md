# Changes from the upstream model

Upstream: `upstream/ArchiSurance-3.1-revised.exchange.xml` - *ArchiSurance Case Study, Version 3.1,
ArchiMate Model Exchange File Format*, The Open Group (Y194), revised export.
SHA-256 `b28d410d370584e9d00304b55915f4f81909574226d22dee1b59299d6637b741`.

The upstream file is kept unmodified. `archisurance.xml` is the Linked.Archi edition made from it by the changes
below.

## 3.1.0-la.1

| # | Change | Count | Why |
| --- | --- | --- | --- |
| 1 | Removed empty `<name>`, `<documentation>` and `<label>` placeholders in nl/es/fr/de (and empty `en` where the schema allows it) | 4,744 names, 560 labels | Every non-English string upstream is empty. Converted, each would become an empty language-tagged label |
| 2 | New model name, documentation, `version="3.1.0-la.1"` and Dublin Core metadata | 1 | Attribution, source and licence that CC BY-SA requires, carried in the model itself |
| 3 | Added property `@id` to every named element: `{element-type}/{name-slug}`, e.g. `application-component/general-crm-system` | 343 | A global identifier that does not depend on this model's `id-…` values. The Linked.Archi converter emits it as `owl:sameAs <ns-global-id + value>`, and other notations (the Backstage catalog) link to the same IRI |
| 4 | Added property `arch:architectureState` to views whose name states the state | 12 Baseline, 10 Target | Keeps baseline and target views apart in a merged graph |
| 5 | Added property `arch:architectureState` to elements that the model itself places in exactly one of the Baseline or Target plateaus | 5 Baseline, 7 Target | Transcribes the model's own plateau aggregation. Elements in both plateaus, or in neither, are left without a state |
| 6 | Removed `viewpoint="Introductory"` | 63 views | An ArchiMate 2.x viewpoint that 3.x no longer has. These views are free-form |

Not changed: element, relationship and view identifiers, names, documentation text, relationships,
diagram layout, organisation (folders).

## Known issues upstream (not changed)

- Ten Association relationships have another relationship as their source (for example, a Flow
  associated with the business object it carries). This is valid ArchiMate, and the Linked.Archi ArchiMate
  converter converts them.
- Grouping "Key Resourcss" (a typo) in the Business Model Canvas view. Its `@id` is
  `grouping/key-resourcss`; correcting the name would change the id.
- Against the Linked.Archi ArchiMate 3.2 SHACL shapes (core, element and relationship shapes, with the ArchiMate
  3.2 ontology and viewpoints), the converted model reports 12 violations and 63 warnings (2026-12-05; the report
  is the graph `graph/validation/archimate` in `archisurance.trig`):
  - 12 business actors are composed into more than one whole.
  - 63 views conform to no ArchiMate 3.x viewpoint. Assigning viewpoints is editorial work planned for a later
    release.
