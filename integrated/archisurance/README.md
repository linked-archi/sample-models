# ArchiSurance

The Open Group's ArchiSurance case study as one Linked.Archi graph: the case's ArchiMate model joined with its
business processes in BPMN, sequence and component diagrams in PlantUML, a LeanIX portfolio and a Backstage
catalog. Each source is converted to RDF in a named graph of its own and linked to the ArchiMate elements it
describes. ArchiSurance is a fictitious insurer.

| | |
| --- | --- |
| RDF | `archisurance.trig` |
| ArchiMate model | `archisurance.xml`, in the ArchiMate Exchange Format: the file the graph's ArchiMate part was converted from. `archisurance.archimate`, the same model as an Archi model, imported from it by Archi 5.7.0 |
| Upstream | `upstream/ArchiSurance-3.1-revised.exchange.xml`, The Open Group's Exchange Format file, unmodified (SHA-256 `b28d410d…637b741`) |
| Languages | ArchiMate 3.1, BPMN 2.0, UML (PlantUML), LeanIX, Backstage |
| Base IRI | `https://linked.archi/examples/archisurance/` |
| Made from | The ArchiMate Exchange Format model `archisurance.xml`, converted with `type-mapping-archimate.yml` ([below](#the-archimate-part)); BPMN 2.0 processes, PlantUML diagrams, a LeanIX workspace export and Backstage catalog descriptors, which are not in this repository |
| Licence | [CC BY-SA 4.0](LICENSE.md), adapted from The Open Group's *ArchiSurance Case Study* v3.1 (CC BY-SA 3.0): see [NOTICE.md](NOTICE.md) |

The graph also records its provenance: the source file each part was converted from and the converter that did
it, and for the BPMN, PlantUML, LeanIX and Backstage parts the commit their sources were read at.

`archisurance.xml` is the Linked.Archi edition of the case study's model: The Open Group's Exchange Format file,
the one in `upstream/`, with an `@id` property on every named element, which gives it a global identifier, and the fixes listed in
[CHANGES.md](CHANGES.md). Any tool that imports the Exchange Format shows these as ordinary properties.

## The ArchiMate part

Converted again on 2026-12-30 by the Linked.Archi ArchiMate converter's release 1.5.0 (`archimate2linkedarchi`
1.5.0), which writes the identifiers the file gives as `dcterms:identifier`, each name in its language, a
connection's ends where the file gives them, the exchange file's notes as notes and its references to views as
references, with their text. Release 1.5.0 also keeps folders that have no name. The file has six of them, so the
190 elements and 382 relationships in those folders are now in a folder of the graph too. The command:

```bash
java -jar archimate2linkedarchi.jar convert --input archisurance.xml --output archimate.trig:TRIG \
  --base https://linked.archi/examples/archisurance/ --model-id archisurance \
  --type-mapping type-mapping-archimate.yml --ns-global-id https://linked.archi/examples/archisurance/id/ \
  --archi-base-url https://pubs.opengroup.org/architecture/case-study-models/archisurance-html/ \
  --ns-vocab 'https://linked.archi/examples/archisurance/vocab#' --emit-direct-rel-triples
```

Its four graphs, `model/archisurance/graph/model`, `…/provenance`, `…/semantic` and `…/views`, are those of
`archisurance.trig`. Its SHACL report, against linked-archi-meta's ArchiMate 3.2 shapes with the ArchiMate 3.2
ontology and viewpoints (`archimate2linkedarchi validate -i archimate.trig -e archimate3-viewpoints`), is
`graph/validation/archimate`. The BPMN, PlantUML, LeanIX and Backstage parts, the
Backstage ownership derived from them (`graph/enrichment`) and the cross-model report are those of the earlier
conversion.
