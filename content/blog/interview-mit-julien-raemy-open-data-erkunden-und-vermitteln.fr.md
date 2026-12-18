---
title: 'UX brief: metadata.swiss prototype'
heading: 'UX brief: metadata.swiss prototype'
subHeading: UX and product design for the merged catalogue of opendata.swiss and I14Y.
---

## What is metadata.swiss?

metadata.swiss is a metadata catalogue to publish, discover and manage several resource types across organisations. It merges the functions of two existing platforms. **opendata.swiss** is the public open data portal: it gives access to data via distributions and documents use cases with a blog and showcases. Its admin UI runs on a CKAN backend and includes harvesting. **I14Y** is the interoperability platform: it is used to create concepts, codelists, mapping tables and data structures, and it also holds a catalogue of datasets, data services and public services. Both platforms have a public UI and a private admin UI.

The purpose of this work is UX and product design, and documentation, for Swiss federal open data infrastructure. The Figma files are still to be defined.

## What will be designed?

The frontend prototypes cover the following objects, in order of priority and depending on capacity: dataset detail page, distribution detail page, catalogue/data page, organisation page, my account page, homepage, showcase page, quality dashboard, dataset series detail page, dataset structures and, last, the harvester dashboard UI.

## metadata.swiss and opendata.swiss

opendata.swiss becomes a dedicated subset of metadata.swiss: a filter on the catalogue, with a frontend tailored to the open data community. The gap analysis showed that the data consumers of opendata.swiss and I14Y are not the same. We therefore propose to focus on metadata.swiss first and then on its filtered version, opendata.swiss.

### metadata.swiss

It is aimed at data stewards, data modelers, developers and public administration staff. Search is metadata-oriented (classes, properties, standards, catalogues, identifiers). Users come in through technical and organisational information and data cataloguing.

### opendata.swiss

It is aimed at data users, researchers, journalists, businesses and the general public. Search is dataset-oriented, with topics, use cases and filtering options. Users come in through data discovery, data use, examples and inspiration.

## Before you start

The opendata.swiss "next" public UI, a Nuxt/Vue 3 frontend, serves as the skeleton for the future metadata.swiss public UI. It is not in production; you can see it in the ABN environment.

### Existing platforms

- [opendata.swiss](https://opendata.swiss)
- [opendata.swiss admin UI](https://ckan.opendata.swiss/)
- [I14Y public UI](https://www.i14y.admin.ch)
- [I14Y admin UI](https://input.i14y.admin.ch)
- [I14Y toolbox](https://toolbox.i14y.admin.ch/)
- [I14Y API console](https://apiconsole.i14y.admin.ch/)

### Code

All repositories are in the [metadata-swiss organisation on GitHub](https://github.com/orgs/metadata-swiss), including the I14Y codebase (metadata-swiss/I14Y) and the new opendata.swiss frontend that serves as the base for metadata.swiss (metadata-swiss/opendata-swiss).

### Web guidelines of the Confederation

- [What is SD Webauftritte (SD-Web)?](https://intranet.edu-sdweb.admin.ch/fr/quest-ce-que-sd-webauftritte)
- [Web guidelines of the Confederation, including standard website or Freebrand](https://intranet.edu-sdweb.admin.ch)
- [All directives of the Swiss design system](https://swiss.github.io/designsystem)

The introduction course *Einführungskurs V3.2 FR* (PDF) explains the NUX concept.

### Handbooks and standards

The *opendata.swiss handbook*, the *I14Y handbook* and the I14Y guide *Leitfaden zur Veröffentlichung von Metadaten auf der Interoperabilitätsplattform – Umsetzung des Artikels 14 EMBAG* describe the current platforms. For accessibility, the platform follows *eCH-0059 Accessibility Standard V3.0*.

## How are detail pages built?

Three HTML prototypes exist. All detail pages follow one template, customised per resource, and the page scrolls instead of using tabs. A dataset detail page has three parts:

1. A **hero section** at the top with the most important information: title, description and data access (distributions and data services).
2. **Additional metadata** in cards or sections: details, catalogues, versioning and relations.
3. A **right column** with actions (subscribe, download) and system information (lifecycle, organisation, metadata quality). This is not the metadata itself.

### What must a dataset page answer?

Data users need to answer two questions quickly: *Is this the right dataset for my needs?* and *Who publishes it, how trustworthy is it, and under what conditions can I use it?* Licence, data actuality and the publisher help build trust, but the focus stays on letting users quickly judge whether the dataset is relevant to them.

## Who uses the platform?

These descriptions are still short and will be extended into personas.

**Data producers** are the federal administration, cantons, communes, state-related companies and private bodies holding data of public interest, with their data stewards, data custodians and data owners. They manage, publish and use metadata via UI and API, search their own and other organisations' metadata, review metadata before publication and harmonise standards between organisations.

**Data consumers** range from public administration and IT staff to citizens, researchers, students, analysts, journalists, developers, companies, start-ups and civil society. They search the catalogue, use metadata via UI and API, submit and view showcases, read the blog and contribute to the code.

**Aggregators and intermediaries** such as data.europa.eu, LINDAS, Visualize, the voting dashboard and the metadata quality dashboard use the metadata via API.

**Policy and strategic decision makers** – data strategy leads, IT management, legal service and compliance – monitor reused standards and harmonisation, digitalisation projects, quality dashboards and KPIs for budgets.

**Platform managers** – the metadata.swiss team (Geschäftsstelle OGD and IOS) and Zazuko – run and support the platform, manage users and monitor metadata quality.

The **technical community** – the portal working group, Local Data Stewards and the eCH expert group – gives feedback and contributes to the platform's evolution and to standardisation.

Producers and consumers both also need a user manual, a changelog and a roadmap.

## What can each role do?

Five roles are defined. Each role can do everything the previous one can, plus more:

- **Anonymous:** search, download, subscribe by email and submit a showcase.
- **DataUser:** also comment, save favourites and subscribe with an account.
- **Submitter:** also edit resources manually.
- **Local Data Steward:** also manage harvesters.
- **Interoperability service:** also manage organisations and the CMS (blog, handbook, showcases, homepage).

None of these roles can manage users or assign roles. The prototypes add a *Delegiertes Management* flag, gated via `data-requires-delegated`.

## Which resources are described?

metadata.swiss covers datasets, data services, dataset series, public services, concepts, mapping tables and organisations.

- **Datasets and data services** follow DCAT, with dcat-ap.ch v3.0.0 as the goal. Fields are described in the I14Y handbook and, for datasets, in the DCAT-AP CH chapter of the opendata.swiss handbook.
- **Organisations** follow DCAT (goal dcat-ap.ch v3.0.0) and FOAF.
- **Data structures** follow SHACL; see the I14Y handbook.
- **Public services, concepts and mapping tables** are described in the input fields of the I14Y handbook.
- **Showcases** have these fields: title, subtitle, URL, description, content type, datasets used, themes, keywords, created by and GitHub account. See the [showcases on opendata.swiss](https://opendata.swiss/de/showcase).

For realistic prototype content, the [I14Y MCP server](https://mcp.i14y.d.c.bfs.admin.ch/mcp) provides real records.

## Open questions

- How is the opendata.swiss filter modelled, and what is meant by "filter"?
- Is the harvester dashboard UI in scope? It was discussed with Fabian and has lower priority than the frontend.
- What should happen with the iFrame visualisations from geocat.ch (map) and LINDAS (Visualize)? See for example [Ziegeleirohstoffe Abbau](https://opendata.swiss/de/dataset/ziegeleirohstoffe-abbau) and "Nettowerbeeinnahmen nach Pressetyp" on opendata.swiss.
- Are the questions that data users need answered on the dataset page, and their priority, part of the workshop?
