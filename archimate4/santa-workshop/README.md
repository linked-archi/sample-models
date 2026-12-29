# Santa's Workshop: from wish to delight

A playful ArchiMate 4.0 model of the North Pole, with a metamodel of its own: how children's wishes are
gathered, evaluated, made in the workshop, delivered on Christmas Eve, and learned from afterwards. Every
name in it is invented; the IRIs are under `example.org`.

| File | What it is | Open it in |
| --- | --- | --- |
| `santa-ops.studio.json` | **Santa Operations**, the metamodel: an extension of ArchiMate 4.0, as a Metamodel Studio project | Metamodel Studio |
| `santa-workshop.trig` | the model: 96 elements, 137 relationships, 5 diagrams, styles, presentations, 3 annotation overlays | la-gram |
| `metamodel/` | the metamodel's six Turtle documents, generated from the project by Metamodel Studio | la-gram, *Upload* |

## Open it

1. **Metamodel Studio.** Open <https://linked-archi.github.io/metamodel-studio/> (or `index.html` in a
   checkout of [metamodel-studio](https://github.com/linked-archi/metamodel-studio)), choose *Open…* and
   pick `santa-ops.studio.json`. Look around, change what you like, and *Save project* over the file.
2. **Generate the documents.** In the studio, *Export asset set*, and unzip it into `metamodel/` here.
   Or, with Node.js: `npx @linked.archi/metamodel-studio generate santa-ops.studio.json -o metamodel/`
   (once the package is installed, the command is `la-studio`). The six files are
   `santa-ops-onto.ttl`, `-shapes.ttl`, `-tax.ttl`, `-viewpoints.ttl`, `-notation.ttl` and `-metamodel.ttl`.
   They are in `metamodel/` already: generate them again only after changing the project. The command
   also puts a copy of the project in `metamodel/`, which this folder does not keep.
3. **la-gram, the metamodel.** *Metamodels › Upload metamodel or asset files… › Choose folder…* and pick
   `metamodel/`: la-gram says it loaded the Santa Operations metamodel. It keeps it in the browser.
4. **la-gram, the model.** *File › Open…* `santa-workshop.trig`. It declares both ArchiMate 4.0 and Santa
   Operations (`arch:modelConformsToMetamodel`), so both are loaded with it.

Open the model before step 3 and its Santa types are *Unclassified*: the metamodel's IRIs are under
`example.org`, so la-gram cannot fetch them.

*Relationship names* on the canvas toolbar writes a line's own name on it, where it has one: *rules out*,
*flies along*, *as an agreed substitute*.

## The metamodel: Santa Operations (`santa:`)

Base `https://example.org/north-pole/santa-ops/`, manifest `…/metamodel#SantaOps`, extending ArchiMate 4.0.

| Element type | Specializes | Drawn as |
| --- | --- | --- |
| Gift Recipient (Child) | `am4:BusinessActor` | pink rounded box |
| Elf Crew | `am4:BusinessActor` | green rounded box |
| Wish | `am4:Requirement` | gold parallelogram |
| Wish Letter | `am4:BusinessObject` | folder |
| Nice List Verdict | `am4:Assessment` | grey octagon |
| Toy Blueprint | `am4:DataObject` | blue box |
| Workshop | `am4:Facility` | brown box |
| Magical Equipment (abstract) | `am4:Equipment` | |
| Workshop Station, Sleigh, Reindeer | Magical Equipment | hexagon, red rounded box, ellipse |
| Gift | `am4:Material` | red box |
| Delivery Route | `am4:DistributionNetwork` | blue parallelogram |
| Chimney | `am4:BusinessInterface` | orange box |
| Thank-You Note | `am4:BusinessObject` | folder |
| Delight Outcome | `am4:Outcome` | orange ellipse |

| Relationship | Predicate | From → to | Specializes |
| --- | --- | --- | --- |
| Wishing (`w`) | `santa:wishesFor` | Gift Recipient → Wish | Association |
| Expression (`e`) | `santa:expresses` | Wish Letter → Wish | Realization |
| Verdict (`j`) | `santa:judges` | Nice List Verdict → Gift Recipient | Association |
| Fulfilment (`l`) | `santa:fulfils` | Gift → Wish | Realization |
| Delivery (`d`) | `santa:deliveredThrough` | Gift → Chimney | Association |
| Harnessing (`h`) | `santa:harnesses` | Sleigh → Reindeer | Aggregation |
| Gratitude (`k`) | `santa:thanksFor` | Thank-You Note → Gift | Association |

Every rule is a pair its ArchiMate 4.0 parent allows. Attributes: `ageYears`, `wishPriority`
(must-have, nice-to-have, dream), `feasibility` (buildable, needs-magic, impossible), `behaviourVerdict`
(nice, mostly nice, naughty; required), `weightKg`, `noseLumens`, `cookiesLeftOut` (yes, no), `delightScore`
(1 to 5). Five viewpoints, one for each diagram, with three stakeholders of its own: Head Elf, Sleigh
Operations Lead, Chief Delight Officer.

## The model

| Diagram | Viewpoint | Shows |
| --- | --- | --- |
| 0 Christmas at a glance | Christmas at a Glance | the value stream, the goal and its driver, a box that opens each stage's diagram |
| 1 Wish intake and evaluation | Wish Intake | children, letters, wishes, Nice List verdicts; receive, digitise, evaluate; the Elf-OCR scanner and the Ledger |
| 2 The workshop | Workshop | plan, build, check, wrap; crews, roles, stations in the Main Toy Workshop; blueprints; which gift fulfils which wish |
| 3 Christmas Eve delivery | Christmas Eve Delivery | load, fly, deliver; Santa, the sleigh and its reindeer, the route; gifts down chimneys |
| 4 Feedback loop | Feedback Loop | the thank-you notes; each child's wish, the gift that fulfils it and how delighted the child was; the goal, and the lessons that flow back into next year's evaluation |

The model follows ArchiMate 4.0's layering: an actor, a crew or a system is assigned to a role, and the
role to a process. Every process has a role that performs it. Every application has an owner: an elf
crew, or Mrs. Claus for the Ledger. All 137 relationships are permitted by ArchiMate 4.0's tables or the
Santa rules, and la-gram's validation reports no violation and no warning from version 0.7.0 on. Version
0.6.0 warns that three applications have no owner, because it does not count a crew as one.

The *Validation* tab lists four informations: each of the four applications *does not expose any service*.
That is not a fault. The model shows who works with an application, and leaves its services out to keep the
diagrams small.

Three children get what they wished for, or something close to it. Max is on the list as *naughty*, with a
letter and a wish in diagram 1 and no gift in the other diagrams.

Eleven relationships are in the model but drawn in no diagram, to keep the diagrams readable: the five
realizations of a value-stream stage by a process, the Wish evaluator's assignments to the two steps
inside *Evaluate wishes*, and the four *owns* associations from an owner to its application. *Draw
relationships…* on an element's right-click menu draws those it has with the others in the diagram.
Six more are shown by nesting instead of a line: the steps inside *Evaluate wishes*, the stations inside
the workshop, the workshop inside the North Pole.

### Presentation styles

- **Style set "North Pole house styles"**: *Nice*, *Lump of coal*, *Needs magic*, *Christmas Eve
  critical*, *North Pole frost* (*File › Settings… › Styles*). Placements are based on them, so changing a
  style changes every diagram.
- **A look per presentation.** Choose *Executive / C-Level* in the toolbar's *Presentation*: *Needs
  magic*, *Nice* and *Christmas Eve critical* get stronger colours, *Fly the Christmas Eve route* turns
  red, and the wishes in diagram 1 show their name alone. *Developer / Engineering* gives *North Pole
  frost* a white fill.
- **An element's own look.** Rudolph has one, a red nose, which his placement in diagram 3 is based on.
- **Labels.** Wishes show their priority and feasibility, verdicts their verdict, reindeer their nose's
  brightness, chimneys whether cookies are left out, outcomes their score.

### Annotations

Three overlays, switched on and off with *Annotations* on the canvas toolbar, and chosen in *Draw in*. From
version 0.7.0 on, ▾ beside the switch shows and hides each of them:

- **Mrs. Claus review, 20 Dec**: Leo's "mostly nice" verdict highlighted with a note; the unicorn's
  "rules out" line in red; the Robot lab over capacity; the plush's 4 out of 5.
- **Elf floor notes**: a *Weather watch* group with two notes, a marker over the flight, the wrapping
  machine that jams on snow globes, and a hint in diagram 0.
- **Santa's sticker book**: cartoon pictures around every diagram, with speech bubbles. Santa and Mrs.
  Claus, elves with a hammer, a gift, letters and a five-star sign, the sleigh flying with its reindeer
  (Rudolph's nose glowing), a sack of presents, a tree, a snowman, the moon, Santa stuck in a chimney,
  milk and cookies, the Nice List scroll, a unicorn plush and a thank-you card. The pictures are SVG,
  kept in the model; the same files are in `stickers/`, to drop on any diagram.

Diagram 0's legend note is part of the diagram, not an overlay.
