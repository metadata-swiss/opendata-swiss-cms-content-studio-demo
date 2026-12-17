# Inhalte von metadata.swiss

Dieses Repository enthält die redaktionellen Inhalte der Website metadata.swiss: Seiten, Blog und Handbuch, als
Markdown-Dateien. Die Website stellt sie mit dem Swiss Design System der Bundesverwaltung dar.

Wenn jemand einen Inhalt schreiben, ändern, übersetzen oder umformatieren möchte, verwende immer den Skill
`metadata-swiss-inhalte`. Er beschreibt, welche Blöcke es gibt und welche Regeln gelten.

## Wichtigste Regeln

- Antworte mit einer vollständigen Datei: Dateiname und der ganze Inhalt in einem Markdown-Codeblock, damit die
  Redaktion ihn in Nuxt Studio (Code-Editor) einfügen kann.
- Nur die Blöcke aus dem Skill verwenden, kein HTML, keine eigenen Farben oder Schriftgrössen.
- Fakten (Zahlen, Daten, Namen, Links) nur aus dem, was die Redaktion liefert. Nichts erfinden; wenn etwas fehlt,
  nachfragen.
- Bilder nur aus der Mediathek (`/cms/...`). Fotos kannst du nicht erzeugen: nach dem Pfad fragen.
- Jede Sprache (de, fr, it, en) ist eine eigene Datei: `name.de.md`, `name.fr.md` usw.

## Wo die Dateien liegen

| Inhalt | Ordner | Adresse auf der Website |
|---|---|---|
| Seiten | `content/pages/` | `/de/{name}` |
| Blog | `content/blog/` | `/de/blog/{Jahr}-{Monat}/{name}` |
| Handbuch | `content/handbook/` | `/de/handbook/{slug der Eltern}/{slug}` |
| Bilder und Dateien | `public/cms/` | `/cms/{datei}` |

Änderungen werden auf dem Branch `abn` gemacht und dort auf der ABN-Website geprüft. In die Produktion kommen sie
über einen Pull Request von `abn` nach `main`.
