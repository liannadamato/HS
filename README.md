# HS · Dynamic Tree from Wikidata

Interactive tree of the Hornbostel-Sachs (HS) classification of musical instruments, built live from Wikidata with SPARQL queries.

**Live page:** https://liannadamato.github.io/HS/

## What it does

- Shows the five main classes (Idiophones, Membranophones, Chordophones, Aerophones, Electrophones) and their subclasses, with their HS codes and a link to each node's Wikidata item.
- Loads data directly from Wikidata in the browser: no server, database or data file to maintain.
- Marks nodes by annotation, each with its own colour:
  - HS classification
  - F. Guizzi revision
  - MIMO revision
  - HS + Guizzi

## Features

| Feature | Description |
| --- | --- |
| **Opening branches** | Click a class or its arrow to load its direct children from Wikidata. |
| **Expand all** | Downloads the whole tree of all five classes (one query per class) and opens every level. |
| **Collapse all** | Closes every branch and clears search and filter. |
| **Legend filter** | After "Expand all", the legend entries become clickable and show only the nodes of that category, together with their ancestors. |
| **Search** | Search by label (Italian or English), HS code, QID or annotation. |
| **List / Diagram** | Two views of the same tree. The diagram can be moved by dragging its background. |
| **Italiano / English** | Switches the label language without new requests to Wikidata. If an item has no label in the chosen language, the other one is used. |
| **Dark / white background** | Interface theme. This choice, like the language, is remembered by the browser. |
| **Export** | CSV, SVG and PNG. For SVG and PNG you can choose the mode (standard or embedding) and the background. |

The legend filter and the search work on nodes that are already loaded.

## Data

All information is read from [Wikidata](https://www.wikidata.org) through the [Query Service](https://query.wikidata.org).

- **Nodes:** items that are an instance of [Q1254773](https://www.wikidata.org/wiki/Q1254773) (HS class), linked by "subclass of" ([P279](https://www.wikidata.org/wiki/Property:P279)).
- **HS codes:** properties [P1762](https://www.wikidata.org/wiki/Property:P1762) and [P13598](https://www.wikidata.org/wiki/Property:P13598).
- **Annotations,** as implemented in the query:
  - **HS:** the same code appears in both P13598 and P1762.
  - **Guizzi:** the code appears in P13598.
  - **MIMO:** the code is in P1762 and the item has a P1762 statement with qualifier [P518](https://www.wikidata.org/wiki/Property:P518) = [Q42968453](https://www.wikidata.org/wiki/Q42968453).
  - If a node has several annotations, its colour follows this order: HS + Guizzi, then MIMO, then Guizzi, then HS.

Because data is read live, the tree changes whenever Wikidata changes.

## Known limitations

- Wikidata requests can be slow or time out (the Query Service limit is 60 seconds). On error, a message appears in the status bar and you can try again.
- An item with several parents on Wikidata appears under each of them.

## Credits

Project related to [RIMAnt](https://liannadamato.github.io/RIMAnt/). Data: Wikidata (CC0).

## AI assistance

The code of this tool was developed with the help of Claude (Anthropic), an AI assistant. The project idea, the data model, the Wikidata queries' logic and the testing against real data are the author's own work.
