# Obsidian-Note-Maker
---
Ein Script zur Erstellung individueller Obsidian Notizen.

## Voraussetzungen:
-  Obsidian
-  Externe Erweiterung: Obsidian-Templater

## Installation
1. Stelle sicher, dass Obsidian und die externe Erweiterung "Obsidian-templater" installiert ist.
2. Erstelle einen neuen Obsidian Vault oder öffne einen bestehenden Vault.
3. Kopiere mit `Git clone` das Projekt «Obsidian Note Maker» von Github oder lade die Zip Datei herunter. Entpacke gegebenenfalls die Zip Datei in dein Obsidian Vault Verzeichnis.
4. Öffne die Einstellungen und gehe unter "Externe Erweiterungen" zu "Templater".
5. Wähle unter "Template folder location" den Ordner `Note-Maker`.
6. Gehe in den Einstellungen zu "Optionen / Tastenkürzel" und suche das Tastenkürzel `Templater: Create new note from template`. Wähle ein Tastenkürzel deiner Wahl.
7. Schliesse die Einstellungen.
8. Erstelle deine erste Notiz mit dem Tastaturkürzel deiner Wahl und wähle "Note-Maker".

## Fehlerbehebung

Wird die Notiz mit dem Fehler `Template Parsing error, aborting` abgebrochen, ist der Pfad in der Datei "config.md" anzupassen.
Hilfe bietet hier die Obsidian Console, die unter Mac mit `cmd + option + i`und unter Windows mit `ctrl + shift + i` aufgerufen werden kann.

## Json Konfiguration

### Schlüssel / Eigenschaften
**active**
`active: true` Standard Wert (Der Schlüssel kann auch gelöscht werden)
`active: false` deaktiviert die Section (ideal für Test und Entwicklungszwecke)

### 1. Haupt-Pools & Steuerungs-Objekte (Top-Level)

|Schlüssel|Datentyp|Mögliche Werte & Beschreibung|
|---|---|---|
|**`noteMetaPool`**|Objekt|Container für die allgemeinen Metadaten-Auswahlen (Ebene 1–3).|
|**`noteMetaDocPool`**|Objekt|Container für die dokumentenspezifischen Metadaten-Auswahlen (Ebene 1–3).|
|**`noteMetaDocTagPool`**|Objekt|Container für die automatischen oder abgefragten Dokument-Tags.|
|**`noteAliasMap`**|Objekt|Steuert die Abfrage von Notiz-Aliasen (`prompt0`, `prompt1`, `mandatory`).|
|**`noteSubTitleMap`**|Objekt|Steuert Überschriften im Notizkörper (z. B. `internalSourceTitle`).|
|**`defaultRefs`**|Objekt|Konfiguration für Standard-Verweise im Abschnitt „Interne Verweise“.|
|**`rangeRefs`<br><br>**|Objekt|Konfiguration für Bereichs-Verweise im Abschnitt „Interne Verweise“.|
### 2. Auswahl- & Tag-Einträge (innerhalb der Pools)

Die einzelnen Einträge tragen fortlaufende Präfix-Schlüssel wie `noteMeta1`, `noteMetaDoc1`, `noteMetaDocTag1` oder `noteMetaDocTagThird1`. Innerhalb dieser Objekte sind folgende Schlüssel einsetzbar:

| Schlüssel                 | Datentyp          | Mögliche Werte & Beschreibung                                                                                                                                                                                                                                                                    |
| ------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **`active`**              | Boolean           | `true` (aktiv) oder `false` (deaktiviert). _(Nach deiner Anpassung an `isActive` ist `true` der Standard, der Schlüssel kann also weggelassen werden.)_                                                                                                                                          |
| **`label`**               | Array (Strings)   | Angezeigte Auswahltexte im Suggester-Dialog. Der Wert ist den Bedürfnissen der Notiz anzupassen. _(Weglassen, wenn ein fester Einzelwert unter `value` direkt übernommen werden soll.)_                                                                                                          |
| **`value`**               | Array oder String | **Als Array:** Rückgabewerte passend zur Reihenfolge in `label` (inkl. Sonderwerten wie `"eintragen"` oder `"inexistent"`).  <br>**Als einzelner String:** Fester Wert (z. B. `"Arbeitsplatz auf A"`), der ohne Dialog übernommen wird.  <br>Der Wert ist den Bedürfnissen der Notiz anzupassen. |
| **`prompt`**              | String            | Fragetext oben im Auswahlfenster (z. B. `"Wähle einen Kategorie Tag"`). Der Wert ist den Bedürfnissen der Notiz anzupassen.                                                                                                                                                                      |
| **`input`**               | String            | Eingabeaufforderung bei manueller Texteingabe. Der Wert ist den Bedürfnissen der Notiz anzupassen.                                                                                                                                                                                               |
| **`input1`<br><br>**      | String            | Zusätzliche Eingabeaufforderung bei Mehrfacheingaben (`multipleManual: true`). Der Wert ist den Bedürfnissen der Notiz anzupassen.                                                                                                                                                               |
| **`manualEntryNumber`**   | Zahl / `null`     | Index-Position (beginnend bei `0`) im `value`-Array, die eine manuelle Texteingabe auslöst, oder `null`.                                                                                                                                                                                         |
| **`unknownEntryNumber`**  | Zahl / `null`     | Index-Position für einen „Unbekannt“-Eintrag im Array, oder `null`.                                                                                                                                                                                                                              |
| **`nonExistEntryNumber`** | Zahl / `null`     | Index-Position für einen „Kein Eintrag“-Wert (z. B. `"inexistent"`), der übersprungen wird, oder `null`.                                                                                                                                                                                         |
| **`multipleManual`**      | Boolean           | `true` (erlaubt mehrere manuelle Eingaben nacheinander via `askList`) oder `false` (nur eine Eingabe via `askRequired`).                                                                                                                                                                         |
| **`meta`**                | Boolean           | `false` (markiert einen Eintrag auf Ebene 3 bei `allowExpansion` als Erweiterung statt regulärem Meta-Feld) oder `true`.                                                                                                                                                                         |
### 3. Bedingungen & Abhängigkeiten (Dependencies)

|Schlüssel|Datentyp|Mögliche Werte & Beschreibung|
|---|---|---|
|**`dependsOnLabel`**|String / Array|Zeigt den Eintrag nur an (oder setzt den festen Wert nur), wenn zuvor ein bestimmtes `label` oder ein bestimmter `value` gewählt wurde. Der Wert ist den Bedürfnissen der Notiz anzupassen.|
|**`dependsOnAllLabels`**|Array (Strings)|Wie `dependsOnLabel`, jedoch müssen **alle** genannten Werte/Labels zuvor gewählt worden sein (UND-Verknüpfung). Der Wert ist den Bedürfnissen der Notiz anzupassen.|
### 4. Verschachtelungsebenen (Hierarchie)

| Schlüssel        | Datentyp | Mögliche Werte & Beschreibung                                                                                                                                                                                                                                                                      |
| ---------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `noteMetaDoc0`   | Objekt   | Definiert die erste Auswahlebene der Top-Level Schlüssel am Beispiel von `noteMetaDocPool`. Darin sind alle Schlüssel enthalten, die für die jeweilige Ebene oder deren Unterebenen benötigt werden.                                                                                               |
| **`selection0`** | Objekt   | Definiert die nächste Auswahlebene. Enthält Unter-Schlüssel, die exakt den gewählten Werten aus Ebene 1 entsprechen (z. B. `"Appliance"`, `"Physisch"`, `"Virtuell"`). Der Wert ist den Bedürfnissen der Notiz anzupassen. Der Wert kann hochgezählt werden Beispiel `selection1` für dritte Ebene |

### 5. Spezielle Schlüssel für Aliase & Überschriften

| Schlüssel                 | Datentyp | Mögliche Werte & Beschreibung                                                                                                         |
| ------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **`prompt0`**             | String   | Erste Eingabeaufforderung für Aliase (`noteAliasMap`). Der Wert ist den Bedürfnissen der Notiz anzupassen.                            |
| **`prompt1`<br><br>**     | String   | Folge-Eingabeaufforderung für weitere Aliase (`noteAliasMap`). Der Wert ist den Bedürfnissen der Notiz anzupassen.                    |
| **`mandatory`**           | Boolean  | `true` (mindestens ein Alias ist Pflicht) oder `false` (optional).                                                                    |
| **`internalSourceTitle`** | String   | Überschrift für den Verweis-Abschnitt (Standard im Skript: `"Interne Verweise"`). Der Wert ist den Bedürfnissen der Notiz anzupassen. |
