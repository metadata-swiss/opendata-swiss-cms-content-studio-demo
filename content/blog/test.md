---
title: Ee
description: Scenario 1 — Common core, Piveau as harvesting service, new frontend
pinned: false
date: '2027-01-06'
---

Scenario 1 — Common core, Piveau as harvesting service, new frontend

!\[\](file:///C:/Users/U80877\~1/AppData/Local/Temp/msohtmlclip1/01/clip_image001.gif)\{height="1" width="681"}# [1. Scenario overview]{style="mso-ansi-language:EN-US"}

[This scenario keeps both platforms, but gives each one a narrower and clearer role.]{style="mso-ansi-language:EN-US"}



[Piveau]{style="mso-ansi-language:EN-US"}



[remains responsible for what it already does well: harvesting catalogues and datasets through Consus and serving the OGD ingestion pipeline. **I14Y CORE** is refactored into the shared business and integration layer for the future platform: authentication and authorisation, validation, API abstraction, Partner API mapping, frontend-serving endpoints, and write/read access for the manually curated I14Y object families.]{style="mso-ansi-language:EN-US"}



[The key architectural move is a **common semantic backend and common search layer**, without forcing all object types into Piveau itself. I14Y CORE is rewritten so that its business layer works against the shared triple store rather than a separate legacy persistence model. Harvested datasets continue to arrive through Piveau; manually maintained I14Y objects are managed through I14Y CORE. A **shared Elasticsearch service** indexes both harvested and manually created objects so the public experience becomes unified even if the authoring paths remain split.]{style="mso-ansi-language:EN-US"}



[On the frontend side, the **Nuxt**]{style="mso-ansi-language:EN-US"}



\[[metadata.swiss](http://metadata.swiss)\]\{style="font-family:Consolas;mso-fareast-font-family:Consolas;
mso-bidi-font-family:Consolas;color:#C9AE75;mso-ansi-language:EN-US"}

[project]{style="'\"mso-ansi-language:
EN-US\"'"}



[becomes the public face for all objects. The current private I14Y UI remains in place first, then is replaced later by a Nuxt-based editorial UI in the same codebase.]{style="mso-ansi-language:EN-US"}



[End state:]{style="mso-ansi-language:EN-US"}



[Nuxt frontend both for admin and public users, one shared search index, one shared semantic storage approach, but still two specialised backend flows: Piveau for harvesting and I14Y CORE for business logic and manual object management.]{style="mso-ansi-language:EN-US"}



[This is the most conservative convergence option: it maximises reuse from both existing solutions and avoids rewriting Piveau for all non-DCAT objects.]{style="mso-ansi-language:EN-US"}



!\[\](file:///C:/Users/U80877\~1/AppData/Local/Temp/msohtmlclip1/01/clip_image002.gif)\{height="2" width="681"}# 2. Architecture diagram

[]{style="mso-no-proof:yes"}



[Components by role:]{style="mso-ansi-language:EN-US"}



!\[\](file:///C:/Users/U80877\~1/AppData/Local/Temp/msohtmlclip1/01/clip_image005.gif)\{height="49" width="5"}[Reuse from ODSn]{style="'\"mso-ansi-language:
EN-US\"'"}

[: Piveau Hub, Consus, Metrics, the Nuxt public UI.]{style="'\"mso-ansi-language:
EN-US\"'"}



[Reuse from I14Y]{style="mso-ansi-language:EN-US"}



[: I14Y CORE, admin functionality and validation logic, Partner/Public API mapping. **New integration work**: 1.shared Elasticsearch indexing, 2.I14Y CORE triple-store refactor. 3. adapt endpoint and object model of open opendatanext with iop admin object and endpoint, 4. Extended Nuxt UI with admin part. 5. Infratrucure work.]{style="mso-ansi-language:EN-US"}



[Flow: harvesters ingest DCAT datasets through **Piveau** into the shared semantic store; editors manage nonharvested or manually curated objects through **I14Y CORE**; both streams feed a **common search index**; the Nuxt frontend presents a unified discovery experience.]{style="mso-ansi-language:EN-US"}



!\[\](file:///C:/Users/U80877\~1/AppData/Local/Temp/msohtmlclip1/01/clip_image006.gif)\{height="2" width="681"}# 3. Technology stack

## [Layer]\{style="font-size:10.5pt;mso-bidi-font-size:

12.0pt;line-height:108%"}[]{style="mso-tab-count:1"}Component[]{style="mso-tab-count:1"}Technology \{#layercomponenttechnology}

| Column 1       | Column 2                                                                                                                                                                      | Column 3                                                                                                 |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Frontend       | Public UI ([[metadata.swiss](http://metadata.swiss)]{style="font-family:Consolas;mso-fareast-font-family:Consolas;mso-bidi-font-family:   Consolas;color:#C9AE75"})  Admin UI | Nuxt / Vue 3, TypeScript Current I14Y private UI first; later Nuxt/Vue 3                                 |
| Business layer | I14Y CORE                                                                                                                                                                     | [.NET / C# (per draft assumption), REST API, validation/business rules]{style="mso-ansi-language:EN-US"} |
| Harvesting     | Piveau Hub + Consus                                                                                                                                                           | Java / Kotlin, Vert.x                                                                                    |
| Quality        | Metrics                                                                                                                                                                       | Piveau Metrics services                                                                                  |
| Persistence    | Shared semantic store                                                                                                                                                         | [RDF triple store (Fuseki, to confirm)]{style="mso-ansi-language:EN-US"}                                 |
| Search         | Unified discovery                                                                                                                                                             | Elasticsearch                                                                                            |
| Auth           | Identity and access                                                                                                                                                           | [Keycloak / current federal identity setup]{style="mso-ansi-language:EN-US"}                             |

[APIs]{style="mso-ansi-language:EN-US"}[]{style="mso-tab-count:1"}External access[]{style="mso-tab-count:1"}Iri API + Partner API through I14Y CORE

The main advantages

[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[1.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[maximization of both two project, the ui of opendatanext the business logic and API of IOP and the harvesting ecosystem of Piveau]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[2.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[The API is stable that the work of frontend and backend can be done in parallel, and the public API can be kept compatible with current I14Y API to reduce migration risk for partners.]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[3.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[This reduces migration risk because the more than 100 existing harvesting flows do not need to be reimplemented.]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[4.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[only one triplestore and elartisearch reduces the long-term maintenance burden and synchronization complexity compared to a split backend.]{style="mso-ansi-language:EN-US"}



!\[\](file:///C:/Users/U80877\~1/AppData/Local/Temp/msohtmlclip1/01/clip_image007.gif)\{height="2" width="681"}# [5. Migration plan]{style="mso-ansi-language:EN-US"}

[This migration plan is structured into three parallel workstreams. Each workstream is expected to require **1-2 developers**, with clear dependency points between semantic modelling, backend refactoring, and frontend extension.]{style="mso-ansi-language:EN-US"}



| Column 1       | Column 2                                                                                                                          | Column 3 | Column 4                                                                              |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------- |
| **Workstream** | **Scope**                                                                                                                         | **Team** | **Dependency**                                                                        |
| Line 1         | [Semantic/RDF definition, Piveau integration and harvesting, infrastructure, end-to-end testing]{style="mso-ansi-language:EN-US"} | 1-2 dev  | [Starts first; enables backend and integration work]{style="mso-ansi-language:EN-US"} |
| Line 2         | [Backend refactoring, including]{style="mso-ansi-language:EN-US"}    [Elasticsearch integration]{style="mso-ansi-language:EN-US"} | 1-2 dev  | [Starts after the semantic/RDF definition is stable]{style="mso-ansi-language:EN-US"} |

[Runs in parallel with Line 2, with final 1-2]{style="mso-ansi-language:EN-US"}



[Line 3]{style="mso-ansi-language:EN-US"}[]{style="'\"mso-tab-count:
1\"'"}Nuxt frontend extension[]{style="'\"mso-tab-count:
1\"'"}endpoint adjustments after backend

dev

refactoring

[]{style="mso-no-proof:yes"}



!\[\](file:///C:/Users/U80877\~1/AppData/Local/Temp/msohtmlclip1/01/clip_image010.gif)\{height="24" width="681"}## [5.3 Detailed workstreams]{style="mso-ansi-language:EN-US"}

### [Line 1 - Semantic/RDF definition, Piveau integration, infrastructure, end-to-end testing]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[1.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[Define how to describe IOP objects in a semantic/RDF model. Because the same triple store is shared with Piveau, the model must be compatible with Piveau.]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[2.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[Create the development subscriptions and environments for Elasticsearch and the triple store.]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[3.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[Migrate a first set of test data into the triple store and Elasticsearch.]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[4.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[Host Piveau and harvesting in the development environment and test its functionality against the shared triple store.]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[5.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[After the backend refactoring is ready, migrate the new backend foundation.]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[6.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[Create the subscription and configuration for ABN.]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[7.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[Create the subscription and configuration for PROD.]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:10.5pt;line-height:112%;mso-ansi-language:
EN-US\"'"}



[8.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[After the frontend is ready, create end-to-end tests.]{style="mso-ansi-language:EN-US"}



### [Line 2 - Backend refactoring, including Elasticsearch integration]{style="mso-ansi-language:EN-US"}



[Dependency: this work starts once the semantic/RDF definition is sufficiently stable.]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[1.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[Define whether the backend should use GraphQL or access SPARQL directly, then validate the feasibility of the chosen approach.]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:10.5pt;
line-height:112%\"'"}[2.]{style="mso-list:Ignore"}[]{style='font:7.0pt "Times New Roman"'}Integrate Elasticsearch.

[]{style="mso-bidi-font-size:10.5pt;line-height:112%"}[3.]{style="mso-list:Ignore"}[]{style='font:7.0pt "Times New Roman"'}Refactor the backend.

### Line 3 - Extend the Nuxt frontend

[This workstream runs in parallel with Line 2. The first steps can begin early because the API is expected to remain stable in this scenario. The final adjustment step happens after backend refactoring is completed.]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[1.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[Refactor the API generator in IOP-Admin from generating an Angular package to generating a Node.js package. This allows the frontend to start working with this client without waiting for the backend to be fully ready, assuming the API remains stable.]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[2.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[Adapt the endpoint from Piveau to the iop-core endpoint.]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:10.5pt;
line-height:112%\"'"}[3.]{style="mso-list:Ignore"}[]{style='font:7.0pt "Times New Roman"'}Extend the admin part.

[]{style="'\"mso-bidi-font-size:10.5pt;line-height:112%;mso-ansi-language:
EN-US\"'"}



[4.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[After the backend refactoring is completed, adjust the frontend to reflect the endpoint changes introduced by the backend.]{style="mso-ansi-language:EN-US"}



[This scenario offers a pragmatic migration path because harvesting can remain stable while semantic modelling, backend refactoring, and frontend convergence progress in parallel with explicit handover points.]{style="mso-ansi-language:EN-US"}



!\[\](file:///C:/Users/U80877\~1/AppData/Local/Temp/msohtmlclip1/01/clip_image002.gif)\{height="2" width="681"}# [6. Team and resources / costs]{style="mso-ansi-language:EN-US"}

[Team composition (indicative):]{style="mso-ansi-language:EN-US"}



[]{style="mso-ansi-language:EN-US"}



!\[\](file:///C:/Users/U80877\~1/AppData/Local/Temp/msohtmlclip1/01/clip_image011.gif)\{height="5" width="5"}[]{style="mso-ansi-language:EN-US"}[]{style="mso-tab-count:1"}1–2 **.NET backend search/integration engines \*\* engi**er\*\* for I14Y CORE refactoring and API compatibility. for Elasticsearch indexing, relevance and synchronisation.

!\[\](file:///C:/Users/U80877\~1/AppData/Local/Temp/msohtmlclip1/01/clip_image012.gif)\{height="116" width="5"}[0.5-1 **semantic/RDF specialist** for definition of the shared graph model, URI design and SHACL alignment. data migration]{style="mso-ansi-language:EN-US"}

[0.5-1 **Piveau/harvesting engineer** for Consus, Hub and shared-store integration.]{style="mso-ansi-language:EN-US"}



[1–2 **Nuxt/frontend engineers** for the public and later editorial UI convergence.]{style="mso-ansi-language:EN-US"}



[0.5 **DevOps engineer** for triple store, search, CI/CD and operations.]{style="mso-ansi-language:EN-US"}



[0.5 **QA/Testing engineer** for contract testing, regression testing and dual-run validation.]{style="mso-ansi-language:EN-US"}



[Cost profile:]{style="mso-ansi-language:EN-US"}



[**medium setup, medium run.**]{style="mso-ansi-language:EN-US"}



!\[\](file:///C:/Users/U80877\~1/AppData/Local/Temp/msohtmlclip1/01/clip_image013.gif)\{height="50" width="5"}[Setup: M.]{style="'\"mso-ansi-language:
EN-US\"'"}

[Major drivers are the I14Y CORE refactor, unified search, frontend convergence and manualobject migration.]{style="mso-ansi-language:EN-US"}



[Run: M.]{style="mso-ansi-language:EN-US"}



[More efficient than fully separate platforms, but less efficient than a true one-backend end state because both Piveau and I14Y CORE remain operationally important.]{style="mso-ansi-language:EN-US"}



| Column 1                                                                                                                                             | Column 2       | Column 3   | Column 4                                                                                                               |
| ---------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------- |
| [7. Risks]{style="font-size:   15.5pt;mso-bidi-font-size:12.0pt;line-height:107%"}    **Risk**                                                       | **Likelihood** | **Impact** | **Mitigation**                                                                                                         |
| [Split responsibility between Piveau and]{style="mso-ansi-language:EN-US"}    [I14Y CORE creates unclear ownership]{style="mso-ansi-language:EN-US"} | Medium         | High       | [Define source-of-truth, graph ownership and operational responsibilities early]{style="mso-ansi-language:EN-US"}      |
| [Search index becomes the practical integration layer instead of the semantic backend]{style="mso-ansi-language:EN-US"}                              | Medium         | Medium     | [Keep shared RDF identifiers and canonical APIs, not only shared search]{style="mso-ansi-language:EN-US"}    documents |
| [Synchronisation lag or inconsistency between harvested and manually created objects]{style="mso-ansi-language:EN-US"}                               | Medium         | High       | [Explicit event/indexing pipeline, reconciliation jobs, freshness monitoring]{style="mso-ansi-language:EN-US"}         |
| [I14Y CORE triple-store refactor is larger than expected]{style="mso-ansi-language:EN-US"}                                                           | Medium         | High       | [Start with a vertical slice and contract tests against current APIs]{style="mso-ansi-language:EN-US"}                 |
| [Public/Partner API behaviour regresses during refactor]{style="mso-ansi-language:EN-US"}                                                            | Medium         | High       | [Versioned APIs, compatibility tests, dual-run period]{style="mso-ansi-language:EN-US"}                                |
| [Semantic model mismatch between Piveau DCAT data and richer I14Y object families]{style="mso-ansi-language:EN-US"}                                  | Medium         | Medium     | [Canonical URI strategy, SHACL validation, explicit crosswalk models]{style="mso-ansi-language:EN-US"}                 |
| [Governance friction between ODSn and]{style="mso-ansi-language:EN-US"}    [I14Y priorities slows delivery]{style="mso-ansi-language:EN-US"}         | Medium         | Medium     | [Shared roadmap, architecture authority and release process]{style="mso-ansi-language:EN-US"}                          |

# [8. Evaluation against criteria]{style="mso-ansi-language:EN-US"}



[Scale:]{style="mso-ansi-language:EN-US"}



[✓✓]{style="\"'font-family:\\"Segoe UI Symbol\\",sans-serif;mso-fareast-font-family:
\\"Segoe UI Symbol\\";mso-bidi-font-family:\\"Segoe UI Symbol\\";mso-ansi-language:
EN-US'\""}



[strong /]{style="mso-ansi-language:EN-US"}



[✓]{style="\"'font-family:\\"Segoe UI Symbol\\",sans-serif;mso-fareast-font-family:
\\"Segoe UI Symbol\\";mso-bidi-font-family:\\"Segoe UI Symbol\\";mso-ansi-language:
EN-US'\""}



[adequate /]{style="mso-ansi-language:EN-US"}



[◐]{style="\"'font-family:\\"Segoe UI Symbol\\",sans-serif;mso-fareast-font-family:
\\"Segoe UI Symbol\\";mso-bidi-font-family:\\"Segoe UI Symbol\\";mso-ansi-language:
EN-US'\""}



[mixed /]{style="mso-ansi-language:EN-US"}



[✗]{style="\"'font-family:\\"Segoe UI Symbol\\",sans-serif;mso-fareast-font-family:
\\"Segoe UI Symbol\\";mso-bidi-font-family:\\"Segoe UI Symbol\\";mso-ansi-language:
EN-US'\""}



[weak.]{style="mso-ansi-language:EN-US"}



| Column 1                              | Column 2 | Column 3                                                                                                                                       | Column 4                                                                                                                                                |
| ------------------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Criterion**                         | **Prio** | **Rating**                                                                                                                                     | **One-line**                                                                                                                                            |
| Costs (setup + ops)                   | 1        | [✓]{style='font-family:   "Segoe UI Symbol",sans-serif;mso-fareast-font-family:"Segoe UI Symbol";   mso-bidi-font-family:"Segoe UI Symbol"'}   | [Balanced cost profile, not the cheapest to run the]{style="mso-ansi-language:EN-US"}    [Elartisearch need a big RAM]{style="mso-ansi-language:EN-US"} |
| Keep it simple                        | 1        | [✓✓]{style='font-family:   "Segoe UI Symbol",sans-serif;mso-fareast-font-family:"Segoe UI Symbol";   mso-bidi-font-family:"Segoe UI Symbol"'}  | [only database only business logic backend only one frontend project easy to maintain]{style="mso-ansi-language:EN-US"}                                 |
| Timeline to delivery                  | 1        | [✓]{style='font-family:   "Segoe UI Symbol",sans-serif;mso-fareast-font-family:"Segoe UI Symbol";   mso-bidi-font-family:"Segoe UI Symbol"'}   | [Likely the fastest credible convergence path]{style="mso-ansi-language:EN-US"}                                                                         |
| Functional requirements  (>80%)       | 1        | [✓✓]{style='font-family:   "Segoe UI Symbol",sans-serif;mso-fareast-font-family:"Segoe UI Symbol";   mso-bidi-font-family:"Segoe UI Symbol"'}* | [Strong because each platform keeps its natural strength]{style="mso-ansi-language:EN-US"}                                                              |
| Technical risks                       | 1        | [✓]{style='font-family:   "Segoe UI Symbol",sans-serif;mso-fareast-font-family:"Segoe UI Symbol";   mso-bidi-font-family:"Segoe UI Symbol"'}   | [Material but manageable integration risks]{style="mso-ansi-language:EN-US"}                                                                            |
| Migration complexity                  | 1        | [✓]{style='font-family:   "Segoe UI Symbol",sans-serif;mso-fareast-font-family:"Segoe UI Symbol";   mso-bidi-font-family:"Segoe UI Symbol"'}   | [Lower than full platform rewrite or full Piveau extension but more than the solution keep all fonction of I14Y]{style="mso-ansi-language:EN-US"}       |
| Implementation effort                 | 1        | [✓]{style='font-family:   "Segoe UI Symbol",sans-serif;mso-fareast-font-family:"Segoe UI Symbol";   mso-bidi-font-family:"Segoe UI Symbol"'}   | [Significant, but clearly below Scenario 2]{style="mso-ansi-language:EN-US"}                                                                            |
| Team know-how                         | 2        | [✓✓]{style='font-family:   "Segoe UI Symbol",sans-serif;mso-fareast-font-family:"Segoe UI Symbol";   mso-bidi-font-family:"Segoe UI Symbol"'}  | [Best alignment with current .NET and existing platform knowledge]{style="mso-ansi-language:EN-US"}                                                     |
| Long-term stability / maintainability | 2        | [✓✓]{style='font-family:   "Segoe UI Symbol",sans-serif;mso-fareast-font-family:"Segoe UI Symbol";   mso-bidi-font-family:"Segoe UI Symbol"'}  | Better than split solution                                                                                                                              |
| User adoption                         | 2        | [✓✓]{style='font-family:   "Segoe UI Symbol",sans-serif;mso-fareast-font-family:"Segoe UI Symbol";   mso-bidi-font-family:"Segoe UI Symbol"'}  | [Unified public experience is a strong benefit]{style="mso-ansi-language:EN-US"}                                                                        |
| Reuse from I14Y                       | 2        | [✓✓]{style='font-family:   "Segoe UI Symbol",sans-serif;mso-fareast-font-family:"Segoe UI Symbol";   mso-bidi-font-family:"Segoe UI Symbol"'}  | Reuses CORE, validation, partner and Iri APIs and current admin model                                                                                   |
| Reuse from ODSn                       | 2        | [✓✓]{style='font-family:   "Segoe UI Symbol",sans-serif;mso-fareast-font-family:"Segoe UI Symbol";   mso-bidi-font-family:"Segoe UI Symbol"'}  | Reuses Piveau, Consus, Metrics and Nuxt public UI                                                                                                       |

[Inheritance of Piveau]{style="mso-ansi-language:EN-US"}[]{style="mso-tab-count:1"}High, because Piveau is used mostly in its native harvesting

[2]{style="mso-ansi-language:EN-US"}[]{style="mso-tab-count:1"}[✓✓]{style="\"'font-family:\\"Segoe UI Symbol\\",sans-serif;mso-fareast-font-family:
\\"Segoe UI Symbol\\";mso-bidi-font-family:\\"Segoe UI Symbol\\";mso-ansi-language:
EN-US'\""}[releases]{style="mso-ansi-language:EN-US"}[]{style="mso-tab-count:1"}role

[\* provisional — validate against the final functional sub-list.]{style="mso-ansi-language:EN-US"}



[Summary:]{style="mso-ansi-language:EN-US"}



[Scenario 1 is the **best compromise option** if the goal is to merge the two solutions quickly without overcommitting to a full backend rewrite. It provides high reuse on both sides, keeps harvesting stable, and enables a unified public frontend. But it requires careful architectural decisions around the shared semantic model, search indexing and many work of refactoring and extension]{style="mso-ansi-language:EN-US"}



!\[\](file:///C:/Users/U80877\~1/AppData/Local/Temp/msohtmlclip1/01/clip_image007.gif)\{height="2" width="681"}# 9. Open questions

[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[1.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[Are all metadata from harvests public data, or will we harvest private data in the future]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[2.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[How will **search indexing ownership** work: one shared pipeline, or separate pipelines writing into a common Elasticsearch cluster?]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[3.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[Does the current I14Y CORE refactor target **SPARQL directly**, or is a GraphQL/abstraction layer]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[4.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[Will all identity be centralised in I14Y CORE?]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[5.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[How are duplicate identifiers, lineage and cross-links handled between Piveau-harvested datasets and I14Y-managed semantic objects?]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[6.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[When is the right time to publish the first release?]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[7.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[when we have no postgres. where should we store the data for keycloak? azureSQL?]{style="mso-ansi-language:EN-US"}



[]{style="'\"mso-bidi-font-size:
10.5pt;line-height:112%;mso-ansi-language:EN-US\"'"}



[8.]{style="mso-list:Ignore"}



[]{style='font:7.0pt "Times New Roman"'}



[Is we always need a end to end test? always in C# or in typescript?]{style="mso-ansi-language:EN-US"}
