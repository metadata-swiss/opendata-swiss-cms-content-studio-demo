---
title: Open Data Maturity Report 2025 Die Schweiz Bleibt DynamischIt
date: '2026-03-02'
pinned: false
---

```markdown
title:'UX brief: metadata.swiss prototype'heading:'UX brief: metadata.swiss prototype'subHeading:UX and product design for the merged catalogue of opendata.swiss and I14Y.

---

## Project at a glancemetadata.swiss is a metadata catalogue to publish, discover and manage several resource types across organisations. It merges the functions of opendata.swiss and I14Y.

| Topic | Specification |
|---|---|
| Purpose | UX/product design and documentation for Swiss federal open data infrastructure |
| metadata.swiss | Goal platform, merged catalogue of opendata.swiss and I14Y |
| opendata.swiss | Public open data portal with access to the data via distributions. Blog and showcases to document use cases. Public UI and private/admin UI (CKAN backend, includes the admin UI for harvesting). |
| I14Y | Interoperability platform focused on creating resources for interoperability (concepts, codelists, mapping tables, data structures). Also includes a catalogue of datasets, data services and public services. Public UI and private/admin UI. |
| Scope of design work | Frontend prototyping for these objects, in order of priority (depending on capacity): dataset detail page, distribution detail page, catalogue/data page, organisation page, my account page, homepage, showcase page, quality dashboard, dataset series detail page, dataset structures, harvester dashboard UI. | | Figma files | To be defined |  ## Positioning of opendata.swiss and metadata.swiss  opendata.swiss becomes a feature, a dedicated subset of metadata.swiss: a filter on the catalogue with a frontend tailored to the open data community. The gap analysis showed that the data consumers of opendata.swiss and I14Y are not the same.

Proposed sequencing: first focus on metadata.swiss, then on its filtered version (opendata.swiss).

| | metadata.swiss | opendata.swiss |
|---|---|---|
| Target audience | Data stewards, data modelers, developers, public administration staff | Data users, researchers, journalists, businesses, general public |
| Search | More metadata-oriented (classes, properties, standards, catalogues, identifiers) | More dataset-oriented, with topics, use cases and filtering options |
| Entry point | Technical and organisational information, data cataloguing | Data discovery, data use, examples, inspiration |

## Existing ecosystem and references  | Item | Link or note | |---|---| | opendata.swiss (production) | [opendata.swiss](https://opendata.swiss) |
| opendata.swiss "next" public UI | Nuxt/Vue 3 frontend. Not deployed to production; serves as the skeleton for the future metadata.swiss public UI. ABN environment: Homepage, opendata.swiss |
| opendata.swiss admin UI | [ckan.opendata.swiss](https://ckan.opendata.swiss/) |
| I14Y public UI | [www.i14y.admin.ch](https://www.i14y.admin.ch) |
| I14Y admin UI | [input.i14y.admin.ch](https://input.i14y.admin.ch) |
| I14Y toolbox | [toolbox.i14y.admin.ch](https://toolbox.i14y.admin.ch/) |
| I14Y API console | [apiconsole.i14y.admin.ch](https://apiconsole.i14y.admin.ch/) |
| Repositories | [metadata-swiss organisation on GitHub](https://github.com/orgs/metadata-swiss) |
| I14Y codebase | metadata-swiss/I14Y: Switzerland's I14Y Interoperability Platform |
| New opendata.swiss frontend (base for metadata.swiss) | metadata-swiss/opendata-swiss |

## Web guidelines of the Confederation  | Topic | Link | |---|---| | What is SD Webauftritte (SD-Web)? | [Qu'est-ce que SD Webauftritte](https://intranet.edu-sdweb.admin.ch/fr/quest-ce-que-sd-webauftritte) |
| Web guidelines of the Confederation | [intranet.edu-sdweb.admin.ch](https://intranet.edu-sdweb.admin.ch) |
| Standard website or Freebrand? | [intranet.edu-sdweb.admin.ch](https://intranet.edu-sdweb.admin.ch) |
| Introduction PDF explaining the NUX concept | Einführungskurs V3.2 FR (PDF) |
| All directives (Swiss design system) | [Swiss design system](https://swiss.github.io/designsystem) |

## Handbooks and standards  | Item | Link or note |
|---|---|
| opendata.swiss handbook | Willkommen – Handbuch Opendata.swiss 1.0 Dokumentation |
| I14Y handbook | Handbuch Interoperabilitätsplattform I14Y |
| I14Y Leitfaden | Leitfaden zur Veröffentlichung von Metadaten auf der Interoperabilitätsplattform – Umsetzung des Artikels 14 EMBAG |

## Prototypes and detail page approach  Three HTML prototypes exist. All detail pages follow one template, customised per resource. The page scrolls instead of ung tabs.

# Proposed structure of a dataset detail page  1. **Hero section** at the top with the most important information: titl description, data cess (distributions and data services).
2. **Additional metadata** in rds or sectis: details, catalogues, versioning, relations.
3. **Right column** with actions (subscribe, download) and system information (lifecycle, organisation, metadata quality). This is not the metadata itself.

### Questions a dataset page must answer for data users  Data users need to answer two questions quickly:

- Is this the right dataset for my needs?
- Who publishes it, how trustworthy is it, and under what conditions can I


```

[---]

[]

[]

[]

[]

[]

[]

[]
