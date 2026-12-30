# NordFreight Ferries

An invented coastal ferry operator, recorded with
[Linked.Archi's definitions of TOGAF 10](https://meta.linked.archi/togaf/onto/): 86 elements from its goals down
to the platforms its applications run on, 106 relationships between them, and 20 views.

| Views | Which |
| --- | --- |
| 12 catalogs | Principles, Organization/Actor, Role, Driver/Goal/Objective, Business Service/Function, Process/Event/Control/Product, Contract/Measure, Data Entity/Data Component, Application Portfolio, Technology Portfolio, Requirements, Implementation Factor |
| 6 matrices | Application/Function, Application/Organization, Role/Application, Application/Data, Data Entity/Business Function, Application/Technology |
| 2 diagrams | Benefits, Application Communication |

[Open it in la-gram](https://app.linked.archi/la-gram/?model=https://raw.githubusercontent.com/linked-archi/sample-models/main/togaf/nordfreight-ferries/nordfreight-ferries.ttl).

la-gram fills in the catalogs and matrices when a view is opened. It reads a matrix from row to column, so three of
them open without marks: Role/Application, Application/Data and Data Entity/Business Function. Swap *Rows* and
*Columns* above the grid, and the marks appear.

rdf2docs 0.4 draws the two diagrams and gives every element a page, but leaves the catalogs and matrices empty.

The model leaves deliberate gaps, so that there is something to find: a function that no application supports, a
goal without an objective, an application with nothing recorded about what it runs on.

61 of the relationships are TOGAF's own. The other 45 are of the Linked.Archi core, between elements that TOGAF's
metamodel does not relate.

## Licence

The model is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The licence covers
Linked.Archi's modelling work only. This is not the official TOGAF documentation and is not endorsed by The Open
Group. TOGAF is a registered trademark of The Open Group. NordFreight Ferries and the people in the model are
invented.
