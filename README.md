## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> Environment Ontology · Independent study guide

[Explore Environment Ontology in WebVOWL](https://webvowl.thompsonaxiomata.com/#envo-official) · [Teaching example in WebVOWL](https://webvowl.thompsonaxiomata.com/#envo-example) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/envo/) · [Publisher resource](https://github.com/EnvironmentOntology/envo) · [Official documentation](https://obofoundry.org/ontology/envo.html)

2026-10-23 · ENVO. Release OWL, including its embedded imports. [Publisher source](https://raw.githubusercontent.com/EnvironmentOntology/envo/v2026-10-23/envo.owl)

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="Environment Ontology (ENVO) architecture: top level, reused ontologies, domain"></a>

**[Starter kit](axiomata/README.md)**: load it into Oxigraph and run sample queries.

<p align="center"><a href="https://thompson-axiomata.github.io/envo/"><img src="https://raw.githubusercontent.com/thompson-axiomata/envo/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of Environment Ontology, 32 of its best-connected classes"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/envo/) · 4,007 classes, 24 properties |
| **Persistent IRI** | <http://purl.obolibrary.org/obo/envo.owl> ([OBO PURL](https://obofoundry.org/id-policy)) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/envo> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/envo/> |
| **License** | [CC0 1.0](https://obofoundry.org/ontology/envo.html) |

Describe the environment of a specimen. A chemical in a sample and the environmental material containing it need separate identifiers.

```mermaid
flowchart LR
    A["Lake"] -->|"contains"| B["Water sample material"]
    B -->|"surrounds"| C["Microorganism"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

**Used in [RootViewer](https://rootviewer.com/)**, a 3D plant growth viewer. RootViewer is a Thompson Axiomata project, owned by Brent Thompson. Its plant profiles use ENVO classes for soil types such as loam.

This Thompson Axiomata fork follows [EnvironmentOntology/envo](https://github.com/EnvironmentOntology/envo) at [`6a67073914`](https://github.com/EnvironmentOntology/envo/commit/6a6707391416c73ea6f2edd98f54ad05594d2e6f). The diagram and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

<p><img src="https://raw.githubusercontent.com/thompson-axiomata/envo/axiomata-docs/resources/brand-mark.svg" width="20" alt=""> Guide by <a href="https://thompsonaxiomata.com/about?utm_source=github&utm_medium=readme&utm_campaign=envo">Brent Alexander Thompson</a>, <a href="https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=envo">Thompson Axiomata LLC</a> · <a href="https://thompsonaxiomata.com/services/ontology-development?utm_source=github&utm_medium=readme&utm_campaign=envo">Ontology development</a> · <a href="https://thompsonaxiomata.com/services/permanent-identifiers?utm_source=github&utm_medium=readme&utm_campaign=envo">Permanent identifiers</a> · <a href="https://learn.thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=envo">Learn</a> · <a href="https://thompsonaxiomata.com/contact?utm_source=github&utm_medium=readme&utm_campaign=envo">Book a call</a></p>

---

[![CI](https://github.com/EnvironmentOntology/envo/actions/workflows/qc.yml/badge.svg)](https://github.com/EnvironmentOntology/envo/actions/workflows/qc.yml)
[![DOI](https://zenodo.org/badge/13996/EnvironmentOntology/envo.svg)](https://zenodo.org/badge/latestdoi/13996/EnvironmentOntology/envo)


# The Environment Ontology


A description of the Environment Ontology (ENVO) is published in the Journal of Biomedical Semantics in an article by [Buttigieg et al.](http://dx.doi.org/10.1186/2041-1480-4-43) and a paper describing its development until mid-2016 is available [here](http://dx.doi.org/10.1186/s13326-016-0097-6) 

Our latest releases are described [here](https://github.com/EnvironmentOntology/envo/releases)

More information and guides for using ENVO in annotation exercises are available at www.environmentontology.org

Please note: ENVO is not an "authority" in itself, but we do try to provide a semantic/ontological expression of existing authoritative classifications alongside project-based or individual knowledge. We aim to create a FAIR compliant space where expressions of this knowledge can co-exist and interoperate. 

## Aim and Scope

ENVO is a domain ontology concerned with "environments" of all kinds and aims to promote standardisation and interoperability of diverse data sets through the concise, controlled description of environment types across several levels of granularity. It is primarily concerned with environments as encountered in ecological applications, but is able to accommodate alternative needs.

ENVO currently deals with 'environmental systems' (i.e. environments) particularly 'biomes' and environments determined by a material entity that assumes the role of an 'environmental feature' (e.g. a digestive tract environment). It also handles 'environmental materials' like soil, water, and so on. 

## Documentation

Check out our [wiki](https://github.com/EnvironmentOntology/envo/wiki) for more documentation, including an [editors' and contributors' guide](https://github.com/EnvironmentOntology/envo/wiki/Adding-classes-to-ENVO)

## Versions
### Stable release versions
ENVO's latest release version can be downloaded in OWL and OBO format from the following links:
http://purl.obolibrary.org/obo/envo.owl

http://purl.obolibrary.org/obo/envo.obo

Please note that the files above include all the imported classes from ontologies referenced by ENVO. If you would like a "simple" version with only ENVO classes, please download it from:
http://purl.obolibrary.org/obo/subsets/envo-basic.obo

Please note that the OBO files are now created from the OWL file. Due to limitations in the OBO format, envo.obo will not offer as much expressibility as envo.owl. Further, **to open envo.obo in OBOEdit 2**, please ensure that dangling axioms are allowed using the advanced view of the "Load Ontology" window.

### Subsets
A subset is a trimmed down version of ENVO. We create subsets for users who want just a few terms for their work. Read more about subsets on [this wiki page](https://github.com/EnvironmentOntology/envo/wiki/Subsets). Several subsets of ENVO classes are identified with the "in_subset" annotation property.

A simple TSV of the subsets (including their labels, definitions, and URIs) is available [here](https://github.com/EnvironmentOntology/envo/blob/master/src/envo/reports/envo-subsetTable.tsv)

More subsets can be generated on request (please post such requests on our [issue tracker](https://github.com/EnvironmentOntology/envo/issues).

### Editors' version
The editors' version of ENVO, envo-edit.owl, can be downloaded here:
https://github.com/EnvironmentOntology/envo/blob/master/src/envo/envo-edit.owl
This version is subject to frequent change and should be used with caution.

## Contact
Please use this GitHub repository's [Issue tracker](https://github.com/EnvironmentOntology/envo/issues) to request new terms/classes or report errors or specific concerns related to the ontology.

If you would like to send a more general comment or question to the EnvO mailing list, please [subscribe and post a message](https://lists.sourceforge.net/lists/listinfo/obo-envo). This open mailing list is the best place to post general questions or comments for discussion in the wider EnvO community. Please note, your posts will be stored in [publicly accessible archives](http://sourceforge.net/mailarchive/forum.php?forum_name=obo-envo).


## History
The repository was moved to this location from https://code.google.com/p/envo/ in March 2015. The legacy issues were automatically migrated. The PURL targets have been updated accordingly.
