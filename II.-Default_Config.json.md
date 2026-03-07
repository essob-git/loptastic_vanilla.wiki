# ⅠI · Konfiguration (Default-Config)

Die **Default-Konfiguration** (`default_config.json`) legt globale Grundeinstellungen für LopTastic fest.  
Sie definiert Standardwerte für Darstellung, Verhalten des Editors, Kommentaroptionen und Phasenbezeichnungen.

Diese Konfiguration wird beim ersten Start geladen  
und kann vom Systemadministrator angepasst oder erweitert werden.

---

## II.1 · Standardkonfiguration

```json
{
  "theme": "light",
  "itemEditor_createdate_DateOnly": "true",
  "itemEditor_deadline_DateOnly": "true", 
  "commentCategories": [
    "Telefonat",
    "Anweisung / Entscheidung",
    "Besprechung / Meeting",
    "E-Mail / Schriftverkehr",
    "Rückfrage / Klärung",
    "Änderungsgrund",
    "Hinweis / Sonstiges"
  ],
  "commentLimit": 150,
  "lists_phase": {
    "1": "Projektvorbereitung",
    "2": "Planung",
    "3": "Ausführungsvorbereitung",
    "4": "Ausführung",
    "5": "Projektabschluss",
    "10": "Sonstiges"
  }
}
```

## II.2 · Beschreibung der Parameter

| Schlüssel | Typ | Beschreibung |
|:-----------|:----|:--------------|
| **theme** | String | Standard-Designmodus (`light` oder `dark`). |
| **itemEditor_createdate_DateOnly** | Boolean | Wenn `true`, zeigt der Item-Editor beim Erstellungsdatum **nur das Datum** (ohne Uhrzeit). |
| **itemEditor_deadline_DateOnly** | Boolean | Wenn `true`, zeigt der Item-Editor bei der **Frist (Deadline)** nur das Datum. |
| **commentCategories** | Array | Liste vordefinierter **Kommentar-Kategorien**, die im Kommentar-Dialog auswählbar sind. |
| **commentLimit** | Integer | Maximale **Zeichenanzahl pro Kommentar** (Standard: 150 Zeichen). |
| **lists_phase** | Objekt | Enthält die **Projektphasen-Zuordnung** (numerischer Code → Textbezeichnung). Wird in der Listenverwaltung, Vorlagen und Berichten verwendet. |

> 💡 Änderungen an diesen Parametern wirken sich nur auf **neu erstellte Projekte** aus,  
> bestehende Projekte behalten ihre gespeicherte Konfiguration.

## II.3 · Kommentar-Kategorien (commentCategories)

Die Kommentar-Kategorien dienen der strukturierten Ablage von Notizen,  
Diskussionen und Änderungsgründen direkt an einem Item.

| Kategorie | Typischer Anwendungsfall |
|:-----------|:--------------------------|
| **Telefonat** | Rückmeldung oder telefonische Absprache |
| **Anweisung / Entscheidung** | Offizielle Entscheidung oder interne Weisung |
| **Besprechung / Meeting** | Gesprächs- oder Sitzungsprotokolle |
| **E-Mail / Schriftverkehr** | Schriftliche Kommunikation |
| **Rückfrage / Klärung** | Nachfrage zu einem Vorgang |
| **Änderungsgrund** | Pflichtfeld bei Änderung wichtiger Felder (z. B. Frist oder Dauer) |
| **Hinweis / Sonstiges** | Allgemeine Notizen oder Zusatzinformationen |

> 💡 Diese Kategorien erscheinen automatisch im Kommentar-Dialog  
> und helfen, Einträge thematisch zu gliedern und später zu filtern.


## II.4 · Phasenbezeichnungen (lists_phase)

Die Phasenbezeichnungen definieren die **Projektabschnitte**,  
die in der Listenverwaltung und den Berichtsvorlagen verwendet werden.

| Code | Bezeichnung | Verwendungszweck |
|:------|:-------------|:------------------|
| `1` | Projektvorbereitung | Vorarbeiten, Grundlagenermittlung, Projektstart |
| `2` | Planung | Technische oder inhaltliche Planungsphase |
| `3` | Ausführungsvorbereitung | Ausschreibung, Vergabe, Vertragsvorbereitung |
| `4` | Ausführung | Umsetzung / Bauphase |
| `5` | Projektabschluss | Dokumentation, Abnahme, Nachbereitung |
| `10` | Sonstiges | Abweichende oder projektspezifische Sonderphasen |

> 🧭 Diese Zuordnung wird u. a. in der **Listenübersicht**, bei **Vorlagen-Platzhaltern**  
> und im **PDF-Export** verwendet.  
> Sie kann pro Projekt angepasst oder erweitert werden.


## II.5 · Anpassung und Erweiterung

Die Datei `default_config.json` liegt im Programmverzeichnis von LopTastic  
und kann mit einem Text-Editor angepasst werden.

**Beispiel:**  
Neue Kommentar-Kategorien hinzufügen:

```json
"commentCategories": [
  "Telefonat",
  "Besprechung / Meeting",
  "Abstimmung mit Auftraggeber"
]

