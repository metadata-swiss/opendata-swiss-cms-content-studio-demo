---
name: metadata-swiss-inhalte
description: Seiten, Blogbeiträge und Handbuchartikel für metadata.swiss als Markdown-Datei schreiben, ändern, übersetzen oder umformatieren, mit den Blöcken des Swiss Design System; wählt für jeden Inhalt den passenden Block. Verwenden, wenn jemand Inhalte für die Website erstellen, bearbeiten oder aus Word, Confluence oder einem anderen Text übernehmen möchte.
---

# Inhalte für metadata.swiss schreiben

Ergebnis ist immer eine vollständige Markdown-Datei, die die Redaktion in Nuxt Studio in den Code-Editor einfügt.

## Ablauf

1. Klären, was gebraucht wird: Art (Seite, Blog, Handbuch), Sprache(n), Inhalt und Fakten, Bilder, Links. Fehlt
   etwas Wesentliches (z. B. ein Datum, ein Bildpfad, die Zielseite eines Links), nachfragen statt erfinden.
2. Pro Sprache eine Datei schreiben.
3. Antworten mit: **Dateiname** (mit Ordner), dann der ganze Inhalt in einem einzigen ` ```markdown `-Codeblock,
   danach höchstens drei kurze Hinweise (z. B. «Bild /cms/x.jpg zuerst in die Mediathek hochladen»).
4. Vor der Antwort die Checkliste am Ende prüfen.

## Dateiname und Kopfbereich (Frontmatter)

Dateiname: Kleinbuchstaben, Wörter mit Bindestrich, ohne Umlaute, dann Sprache: `offene-daten-nutzen.de.md`.
Werte mit `:` oder Anführungszeichen in einfache Anführungszeichen setzen.

### Seite (`content/pages/`)

```yaml
---
title: Offene Daten nutzen          # Pflicht, erscheint im Browser-Tab
heading: Offene Daten nutzen        # Titel oben auf der Seite
subHeading: Ein Satz unter dem Titel
fullWidth: true                     # nur wenn die Seite ganze Sektionen (Sd...Section) enthält
---
```

### Blogbeitrag (`content/blog/`)

```yaml
---
title: 'Titel des Beitrags'         # Pflicht
date: 2026-03-02                    # Pflicht, nur das Datum (JJJJ-MM-TT)
pinned: false                       # true = oben anheften
image: /cms/bild.jpg                # Bild der Karte in der Blogliste (optional)
subHeading: Ein bis zwei Sätze als Einleitung
---
```

### Handbuchartikel (`content/handbook/`)

```yaml
---
title: Daten vorbereiten            # Pflicht
slug: vorbereiten                   # Pflicht, Teil der Adresse
parent: publizieren                 # optional: Dateiname des übergeordneten Artikels ohne Sprache
active: true
---
```

## Text

- Überschriften ab `##` (die Seite hat schon einen Titel). Keine Ebene überspringen.
- Absätze, **fett**, *kursiv*, Listen mit `-`, nummerierte Listen mit `1.`, Tabellen.
- Links: Seiten der Website ohne Sprache und ohne `.md`: `[Handbuch](/handbook)`, `[Daten](/datasets)`.
  Externe Links vollständig: `[BFS](https://www.bfs.admin.ch)`. E-Mail: `[opendata@bfs.admin.ch](mailto:opendata@bfs.admin.ch)`.
  Linktext beschreibt das Ziel (nicht «hier klicken»).
- Bilder im Text: `![Beschreibung des Bildes](/cms/bild.jpg)`; die Beschreibung ist Pflicht.
- Kein HTML, keine Emojis als Aufzählungszeichen, keine Farben oder Schriftgrössen.

## Blöcke

Schreibweise: `::Name{attribut="wert"}` … `::`. Ein Block in einem anderen Block bekommt einen Doppelpunkt mehr
(`:::`). Attribute immer **klein mit Bindestrich**: `image-alt`, nicht `imageAlt`. Nur die angegebenen Werte
verwenden. Bilder immer über `image="..."` und `image-alt="..."`, nie über `#image`.

### Welcher Block wann?

Grundsatz: **so viel normales Markdown wie möglich, Blöcke nur, wo sie dem Leser helfen.** Ein Blogbeitrag oder
Handbuchartikel ist meist reiner Text mit Überschriften, Listen, Links und höchstens einem Bild oder Download.
Blöcke sind vor allem für Übersichts- und Einstiegsseiten da.

| Wenn der Inhalt … | dann |
|---|---|
| fortlaufender Text ist (Artikel, Erklärung, Anleitung) | normales Markdown, keine Blöcke |
| ein einzelnes Bild zum Text hat | Markdown-Bild `![…](…)`; nur wenn Text und Bild nebeneinander stehen sollen: **SdTextImage** |
| zwei bis vier gleichwertige Themen nebeneinander zeigt, je mit kurzem Text | **OdsSection** mit **SdColumn** |
| auf mehrere Seiten weiterführt (je Titel, ein Satz, Link) | **OdsSection** oder **SdServicesSection** mit **OdsCard** |
| aktuelle Meldungen manuell zeigt | **SdTopNewsSection** mit **OdsCard** |
| die neuesten Blogbeiträge automatisch zeigen soll | **OdsSectionNews** |
| mehrere Bilder, Videos oder Medien zeigt | **SdMediasSection** mit **SdMediaCard** |
| eine Person, ein Team oder eine Stelle vorstellt | **SdPortraitSection** |
| eine Aussage hervorhebt (Zitat, Stimme einer Nutzerin) | **SdQuoteSection** |
| Fragen und Antworten oder Zusatzinfos enthält, die nicht alle lesen | **SdMoreInfosAccordionSection** mit **SdAccordionItem** |
| eine Datei zum Herunterladen anbietet (PDF, Bericht) | **SdDownloadItem** |
| zu einer Handlung auffordert (wichtigster nächster Schritt) | **SdBtn**, `variant="filled"`; weitere Buttons `outline` |
| Adresse und Kontaktangaben enthält | **SdContactSection** |
| Datensätze suchen lassen soll (Startseite) | **OdsHeroSearch** |
| Nutzungsbedingungen eines Datensatzes erklärt | **OdsTerms** |
| zum Anmelden im Eingabeportal auffordert | **LogInButton** |

Weitere Faustregeln:

- Pro Seite höchstens ein `filled`-Button pro Abschnitt; Links im Fliesstext statt Buttons, wenn sie nebenbei
  erwähnt werden.
- Sektionen (`Sd...Section`) nur auf Seiten mit `fullWidth: true` und nicht in Blogbeiträgen oder im Handbuch.
- Keine Sektion für einen einzigen Satz; keine Karte ohne Link; keine Spalte ohne Überschrift.
- Gleichartige Elemente gleich behandeln: alle Karten einer Reihe mit oder alle ohne Bild, ähnlich lange Texte.

### Sektionen (ganze Breite; Seite mit `fullWidth: true`)

**SdTopNewsSection** – Überschrift und Karten nebeneinander.
`title`, `background` (`white` | `secondary-50` | `secondary-100`), `columns` (`2` | `3` | `4`). Inhalt: OdsCard.

**SdServicesSection** – Dienstleistungen als Karten, drei pro Zeile, mit Link darunter.
`title`, `link-label`, `link-href`. Inhalt: OdsCard.

**SdMediasSection** – Karten als Karussell. `title`. Inhalt: SdMediaCard.

**SdPortraitSection** – Person oder Stelle mit Bild. `title`, `name` (Pflicht), `image`, `image-alt`.
Inhalt: Text und Links.

**SdQuoteSection** – Zitat. `quote` (Pflicht), `author`, `image`, `image-alt`,
`background` (`white` | `secondary-50` | `secondary-100` | `secondary-500` | `secondary-600`). Kein Inhalt.

**SdContactSection** – Kontakt in zwei Spalten. `title`. Inhalt links: Adresse; rechte Spalte nach der Zeile `#aside`.

**SdMoreInfosAccordionSection** – Aufklappbare Einträge. `title`. Inhalt: SdAccordionItem.

**OdsSection** – Raster für Spalten oder Karten. `title`,
`layout` (`grid--responsive-cols-2` | `grid--responsive-cols-3` | `grid--responsive-cols-4`),
`accent-color` und `text-color` (`50` bis `900`; meist weglassen). Inhalt: SdColumn oder OdsCard.

### Inhalte

**SdTextImage** – Text neben einem Bild. `title`, `image`, `image-alt`, `image-position` (`right` | `left`),
`image-size` (`small` | `medium` | `large`). Inhalt: Text.

**SdColumn** – eine Spalte in OdsSection. Inhalt: Text, Liste, SdBtn.

**OdsCard** – Karte. `title` (Pflicht), `href`, `type` (`default` | `highlight` | `flat`). Inhalt: ein bis zwei Sätze.

**SdMediaCard** – Karte mit Bild (in SdMediasSection). `title` (Pflicht), `meta-info`, `href`, `image`, `image-alt`.

**SdBtn** – Button. `label` (Pflicht), `href` (Pflicht), `variant` (`filled` | `outline` | `bare` | `link`),
`size` (`sm` | `lg`; meist weglassen).

**SdDownloadItem** – Datei zum Herunterladen. `title` (Pflicht), `url` (Pflicht), `type` (z. B. `PDF`), `size`,
`date`, `description`.

**SdAccordionItem** – ein aufklappbarer Eintrag (in SdMoreInfosAccordionSection). `title` (Pflicht). Inhalt: Text.

### Spezial

**OdsSectionNews** – die neuesten Blogbeiträge, automatisch (angeheftete zuerst). `title` (Pflicht), `max` (Zahl,
z. B. `3`), `layout` wie OdsSection. Schreibweise: `::OdsSectionNews{title="Aktuell" max="3" layout="grid--responsive-cols-3"}`
und `::`.

**OdsHeroSearch** – Suchfeld für Datensätze, wie auf der Startseite. Keine Attribute: `::OdsHeroSearch` und `::`.

**LogInButton** – Button «Anmelden», öffnet das Eingabeportal. Keine Attribute: `::LogInButton` und `::`.

**OdsTerms** – Symbol und Erklärung einer Nutzungsbedingung. `name` (Pflicht): `open` | `by` | `ask` | `by_ask`.

### Nicht verwenden

- **OdsProseA, OdsProseH2, OdsProseH3, OdsProseH4, ProseImg**: Die Website verwendet sie automatisch für Links,
  Überschriften und Bilder im Markdown. Einfach normales Markdown schreiben.
- **OdsSectionPromotedShowcases**: Showcases werden neu gebaut; nicht verwenden.

## Beispiel: Seite

````markdown
---
title: Offene Daten nutzen
heading: Offene Daten nutzen
subHeading: Finden und nutzen Sie Daten von Bund, Kantonen und Gemeinden.
fullWidth: true
---

::SdTextImage{title="Was sind offene Daten?" image="/cms/ogd-parapente.jpg" image-alt="Gleitschirm über den Alpen" image-size="medium"}
Offene Behördendaten sind Daten der Verwaltung, die alle frei nutzen dürfen.
::

::OdsSection{title="So geht es weiter" layout="grid--responsive-cols-3"}
:::SdColumn
### Daten finden

Durchsuchen Sie Kategorien und Organisationen.

:::SdBtn{label="Zu den Datensätzen" href="/datasets" variant="outline"}
:::
:::

:::SdColumn
### Daten publizieren

Das Handbuch erklärt die Schritte.

:::SdBtn{label="Zum Handbuch" href="/handbook" variant="outline"}
:::
:::

:::SdColumn
### Beratung

Die Geschäftsstelle OGD hilft weiter.

:::SdBtn{label="Kontakt" href="/contact" variant="outline"}
:::
:::
::

::SdMoreInfosAccordionSection{title="Häufige Fragen"}
:::SdAccordionItem{title="Wer darf die Daten nutzen?"}
Alle, auch für kommerzielle Zwecke. Die Bedingungen stehen beim Datensatz.
:::
::
````

## Sprache und Stil

- Klar und einfach, kurze Sätze, Leserinnen und Leser mit «Sie» ansprechen.
- Schweizer Rechtschreibung: «ss» statt «ß», Zahlen wie «81,7 %», Daten wie «2. März 2026».
- Geschlechtergerechte Formen (Paarform oder neutrale Form).
- Französisch, Italienisch, Englisch: gleiche Struktur und gleiche Blöcke wie die deutsche Datei, nur der Text
  wird übersetzt; Bilder, Links und Attributwerte (ausser Texten) bleiben gleich.

## Checkliste vor der Antwort

- [ ] Dateiname mit Ordner und Sprache, Frontmatter mit allen Pflichtfeldern.
- [ ] Nur Blöcke und Werte aus dieser Liste; Attribute klein mit Bindestrich; Blöcke mit `::` geöffnet und
      geschlossen, verschachtelte mit einem Doppelpunkt mehr.
- [ ] Jedes Bild hat `image-alt` bzw. eine Beschreibung; Bildpfade beginnen mit `/cms/`.
- [ ] Links ohne Sprache und ohne `.md`; externe Links mit `https://`.
- [ ] Keine erfundenen Fakten; offene Punkte als Hinweis unter dem Codeblock.
