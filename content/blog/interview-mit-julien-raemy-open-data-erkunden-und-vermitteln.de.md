---
title: 'UX brief: metadata.swiss prototype'
date: '2026-12-16'
pinned: false
subHeading: UX and product design for the merged catalogue of opendata.swiss and I14Y.
heading: 'UX brief: metadata.swiss prototype'
fullWidth: true
---

::ods-section{layout="grid--responsive-cols-3" title="Project at a glance"}
  :::sd-column
  ### [metadata.swiss](http://metadata.swiss)

  The goal platform: a metadata catalogue to publish, discover and manage several resource types across organisations. It merges the functions of opendata.swiss and I14Y.
  :::

  :::sd-column
  ### opendata.swiss

  Public open data portal with access to the data via distributions. Blog and showcases document use cases. Public UI and private/admin UI (CKAN backend, includes the admin UI for harvesting).
  :::

  :::sd-column
  ### I14Y

  Interoperability platform for creating interoperability resources: concepts, codelists, mapping tables, data structures. Also a catalogue of datasets, data services and public services. Public UI and private/admin UI.
  :::
::

## Scope of the design work

**Purpose:** UX/product design and documentation for Swiss federal open data infrastructure. Figma files are still to be defined.

Frontend prototyping for these objects, in order of priority (depending on capacity):

1. Dataset detail page
2. Distribution detail page
3. Catalogue/data page
4. Organisation page
5. My account page
6. Homepage
7. Showcase page
8. Quality dashboard
9. Dataset series detail page
10. Dataset structures
11. Harvester dashboard UI

::ods-section{layout="grid--responsive-cols-2" title="Positioning of metadata.swiss and opendata.swiss"}
  :::sd-column
  ### metadata.swiss

  - **Audience:** data stewards, data modelers, developers, public administration staff
  - **Search:** metadata-oriented (classes, properties, standards, catalogues, identifiers)
  - **Entry point:** technical and organisational information, data cataloguing
  :::

  :::sd-column
  ### opendata.swiss

  - **Audience:** data users, researchers, journalists, businesses, general public
  - **Search:** dataset-oriented, with topics, use cases and filtering options
  - **Entry point:** data discovery, data use, examples, inspiration
  :::
::

opendata.swiss becomes a dedicated subset of metadata.swiss: a filter on the catalogue with a frontend tailored to the open data community. The gap analysis showed that the data consumers of opendata.swiss and I14Y are not the same. **Proposed sequencing:** first metadata.swiss, then its filtered version, opendata.swiss.

::ods-section{layout="grid--responsive-cols-3" title="Existing ecosystem"}
  :::ods-card{href="https://opendata.swiss" title="opendata.swiss"}
  The production portal.
  :::

  :::ods-card{href="https://ckan.opendata.swiss/" title="opendata.swiss admin UI"}
  CKAN backend, including harvesting.
  :::

  :::ods-card{href="https://www.i14y.admin.ch" title="I14Y public UI"}
  Public interface of the interoperability platform.
  :::

  :::ods-card{href="https://input.i14y.admin.ch" title="I14Y admin UI"}
  Input portal for I14Y.
  :::

  :::ods-card{href="https://toolbox.i14y.admin.ch/" title="I14Y toolbox"}
  Tools around the I14Y platform.
  :::

  :::ods-card{href="https://apiconsole.i14y.admin.ch/" title="I14Y API console"}
  Explore and test the I14Y API.
  :::

  :::ods-card{href="https://github.com/orgs/metadata-swiss" title="metadata-swiss on GitHub"}
  Repositories, including the I14Y codebase (metadata-swiss/I14Y) and the new frontend (metadata-swiss/opendata-swiss).
  :::
::

The **opendata.swiss "next" public UI** is a Nuxt/Vue 3 frontend. It is not deployed to production and serves as the skeleton for the future metadata.swiss public UI. It can be seen in the ABN environment.

::ods-section{layout="grid--responsive-cols-3" title="Web guidelines of the Confederation"}
  :::ods-card{href="https://intranet.edu-sdweb.admin.ch/fr/quest-ce-que-sd-webauftritte" title="What is SD Webauftritte?"}
  Introduction to SD-Web.
  :::

  :::ods-card{href="https://intranet.edu-sdweb.admin.ch" title="Web guidelines"}
  The guidelines, including the choice between standard website and Freebrand.
  :::

  :::ods-card{href="https://swiss.github.io/designsystem" title="Swiss design system"}
  All directives of the design system.
  :::
::

Also relevant: the introduction PDF explaining the NUX concept (Einführungskurs V3.2 FR).

## Handbooks and standards

- opendata.swiss handbook: *Willkommen – Handbuch Opendata.swiss 1.0 Dokumentation*
- I14Y handbook: *Handbuch Interoperabilitätsplattform I14Y*
- I14Y guide: *Leitfaden zur Veröffentlichung von Metadaten auf der Interoperabilitätsplattform – Umsetzung des Artikels 14 EMBAG*
- Accessibility: *eCH-0059 Accessibility Standard V3.0* (eCH E-Government Standards)

## Detail page approach

Three HTML prototypes exist. All detail pages follow one template, customised per resource. The page scrolls instead of using tabs.

::ods-section{layout="grid--responsive-cols-3" title="Proposed structure of a dataset detail page"}
  :::sd-column
  ### 1. Hero section

  The most important information at the top: title, description and data access (distributions and data services).
  :::

  :::sd-column
  ### 2. Additional metadata

  Cards or sections for details, catalogues, versioning and relations.
  :::

  :::sd-column
  ### 3. Right column

  Actions (subscribe, download) and system information (lifecycle, organisation, metadata quality). This is not the metadata itself.
  :::
::

### What data users need to know quickly

- **Is this the right dataset for my needs?**
- **Who publishes it, how trustworthy is it, and under what conditions can I use it?**

Suggested trust indicators: licence, data actuality, publisher or organisation. The focus remains on letting users quickly assess whether the dataset is relevant to them.

::ods-section{layout="grid--responsive-cols-3" title="User types"}
  :::sd-column
  ### Data producers

  Federal administration, cantons, communes, state-related companies, private bodies holding data of public interest; data stewards, data custodians (IT), data owners.

  - Manage, publish and use metadata via UI and API
  - Search their own and other organisations' metadata
  - Review metadata before publication
  - Harmonise standards between organisations
  - Changelog, roadmap and user manual
  :::

  :::sd-column
  ### Data consumers

  Public administration, data and IT staff, citizens, researchers, students, analysts, journalists, developers, companies and start-ups, civil society.

  - Search the metadata catalogue
  - Use metadata via UI and API
  - Submit and view showcases, read the blog
  - Use and contribute to the application code
  - Changelog, roadmap and user manual
  :::

  :::sd-column
  ### Aggregators and intermediaries

  Services using the catalogue: data.europa.eu, LINDAS, Visualize, voting dashboard, metadata quality dashboard.

  - Use metadata via API
  :::

  :::sd-column
  ### Policy and strategic decision makers

  Data strategy and digital transformation leads, IT management, legal service, compliance.

  - Monitor reused standards and harmonisation
  - Follow digitalisation projects and quality dashboards
  - KPIs for budgets
  :::

  :::sd-column
  ### Platform managers

  metadata.swiss team (Geschäftsstelle OGD and IOS), Zazuko.

  - Run and support the platform
  - User management
  - Monitor metadata quality
  :::

  :::sd-column
  ### Technical community

  Portal working group, Local Data Stewards, eCH expert group.

  - Feedback
  - Platform evolution
  - Standardisation
  :::
::

These descriptions are still short and will be extended into personas.

## Roles and permissions

Five roles are defined. The prototypes add a *Delegiertes Management* flag, gated via `data-requires-delegated`.

| Feature                                         | Anonymous   | DataUser | Submitter | Local Data Steward | Interoperability service |
| ----------------------------------------------- | ----------- | -------- | --------- | ------------------ | ------------------------ |
| Search                                          | Yes         | Yes      | Yes       | Yes                | Yes                      |
| Download                                        | Yes         | Yes      | Yes       | Yes                | Yes                      |
| Subscribe                                       | Yes (email) | Yes      | Yes       | Yes                | Yes                      |
| Comments                                        | No          | Yes      | Yes       | Yes                | Yes                      |
| Favourites                                      | No          | Yes      | Yes       | Yes                | Yes                      |
| Submit showcase                                 | Yes         | Yes      | Yes       | Yes                | Yes                      |
| Edit resource manually                          | No          | No       | Yes       | Yes                | Yes                      |
| Manage harvesters                               | No          | No       | No        | Yes                | Yes                      |
| Manage users                                    | No          | No       | No        | No                 | No                       |
| Manage organisations                            | No          | No       | No        | No                 | Yes                      |
| Assign roles                                    | No          | No       | No        | No                 | No                       |
| Manage CMS (blog, handbook, showcase, homepage) | No          | No       | No        | No                 | Yes                      |

::sd-more-infos-accordion-section{title="Resource documentation"}
  :::sd-accordion-item{title="Datasets"}
  Standard: DCAT, goal dcat-ap.ch v3.0.0. See the I14Y handbook (*Eingabefelder Datensatz*) and the opendata.swiss handbook (*DCAT-AP CH*).
  :::

  :::sd-accordion-item{title="Data services"}
  Standard: DCAT, goal dcat-ap.ch v3.0.0. See the I14Y handbook (*Eingabefelder API*).
  :::

  :::sd-accordion-item{title="Organisations"}
  Standards: DCAT (goal dcat-ap.ch v3.0.0) and FOAF.
  :::

  :::sd-accordion-item{title="Data structures"}
  Standard: SHACL. See the I14Y handbook (*Felder zur Beschreibung einer Struktur*).
  :::

  :::sd-accordion-item{title="Public services"}
  See the I14Y handbook (*Eingabefelder Behördenleistung*).
  :::

  :::sd-accordion-item{title="Concepts"}
  See the I14Y handbook (*Eingabefelder Konzept*).
  :::

  :::sd-accordion-item{title="Mapping tables"}
  See the I14Y handbook (*Eingabefelder Mapping-Tabelle*).
  :::

  :::sd-accordion-item{title="Showcases"}
  Defined fields: title, subtitle, showcase URL, description, content type, dataset(s) used, theme(s), keywords, created by, GitHub account. Examples: [opendata.swiss showcases](https://opendata.swiss/de/showcase).
  :::
::

The [I14Y MCP server](https://mcp.i14y.d.c.bfs.admin.ch/mcp) provides real records for realistic prototype content.

## Open questions

- How is the opendata.swiss filter modelled, and what is meant by "filter"?
- Is the harvester dashboard UI in scope? It was discussed with Fabian and has lower priority than the frontend.
- What should happen with the iFrame visualisations from geocat.ch (map) and LINDAS (Visualize)? Examples: [Ziegeleirohstoffe Abbau](https://opendata.swiss/de/dataset/ziegeleirohstoffe-abbau) and "Nettowerbeeinnahmen nach Pressetyp" on opendata.swiss.
- Are the questions data users need answered on the dataset page, and their priority, part of the workshop?
