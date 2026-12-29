# Environment Ontology (ENVO) at a glance

![Environment Ontology (ENVO) overview: Top level; Reused ontologies; Domain](overview.svg)

Drawn from ENVO 2026-10-23. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Top level | Continuants (19), Occurrents (6) |
| Reused ontologies | ChEBI chemicals (835), Uberon anatomy (597), FoodOn (440), PATO qualities (400), NCBI Taxonomy (193), Plant Ontology (48) |
| Domain | Astronomical body part (791), Environmental material (697), Environmental system process (457), Environmental system (456), Construction (290), Layer (254), Manufactured product (252), Mass of environmental material (160) |

## Relationships on the map

- Environmental system process → `has participant` → Environmental material
- Environmental material → `has part` → ChEBI chemicals
- Astronomical body part → `composed primarily of` → Environmental material
- Astronomical body part → `adjacent to` → Layer
- Environmental system → `participates in` → Environmental system process
- Astronomical body part → `formed as result of` → Environmental system process
- Layer → `composed primarily of` → Environmental material
- Environmental system → `determined by` → Uberon anatomy
- Construction → `capable of` → Environmental system process

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
