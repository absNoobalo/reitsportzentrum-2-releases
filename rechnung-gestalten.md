# Rechnung selbst gestalten

Schrift, Farben, Logo und Aufbau der Rechnung bestimmt eine Vorlage. Das ist eine Textdatei mit der Endung `.typ`, geschrieben in der Sprache [Typst](https://typst.app/docs). Für die Beispiele unten tauschst du nur einzelne Werte aus.

| Mitgelieferte Vorlage | Nach den vier Beispielen unten |
|---|---|
| ![Schlichte Rechnung der mitgelieferten Vorlage](bilder/beispielrechnung.png) | ![Dieselbe Rechnung mit anderer Farbe und Schrift und mit QR-Code](bilder/beispielrechnung-angepasst.png) |

## So geht es

1. Unter **Einstellungen → Rechnungen** bei „Eigene Rechnungsvorlage“ auf **Mitgelieferte speichern …** klicken.
2. Die Datei in einem Texteditor öffnen, unter Windows zum Beispiel im Editor (Notepad). Word eignet sich nicht.
3. Ändern und speichern.
4. Im Programm auf **Vorlage einsetzen …** klicken und die Datei auswählen.
5. Mit **Vorschau als PDF** ansehen. Dafür muss es mindestens eine Rechnung geben, ein Entwurf genügt.

Nach jeder weiteren Änderung wiederholst du die Schritte 4 und 5. Vor dem Übernehmen erzeugt das Programm eine Proberechnung. Schlägt sie fehl, bleibt die bisherige Vorlage aktiv, und das Programm zeigt den Fehler an.

Gefällt dir das Ergebnis nicht, führt **Eigene Vorlage entfernen** zurück zur mitgelieferten. Schon fertige Rechnungen ändern sich nicht.

## Beispiele

Suche in der Datei jeweils die erste Zeile und ersetze sie durch die zweite.

### Farbe ändern

```typ
#let accent = rgb(d.design.accent)
#let accent = rgb("#1f4e79")
```

Farbwerte wie `#1f4e79` findest du mit jeder Farbauswahl im Internet. Für die Überschriften änderst du genauso die Zeile `#let heading-color = rgb(d.design.heading)`. Ohne Änderung gelten die Farben aus **Einstellungen → Betrieb**.

### Schrift ändern

```typ
#set text(font: "Liberation Sans", size: 10pt, lang: "de", region: "DE")
#set text(font: "Lato", size: 10pt, lang: "de", region: "DE")
```

Zur Wahl stehen `Liberation Sans`, `Lato` und `Crimson Text` (mit Serifen). Andere Schriften kennt das Programm nicht.

### Überschrift größer

```typ
#text(15pt, weight: "bold", fill: heading-color)[#d.title Nr. #d.number]
#text(20pt, weight: "bold", fill: heading-color)[#d.title Nr. #d.number]
```

### QR-Code zum Bezahlen

Diese Zeilen kommen ganz ans Ende der Datei:

```typ
#if d.payment.girocode {
  v(4mm)
  grid(
    columns: (25mm, 1fr),
    column-gutter: 5mm,
    align: horizon,
    image("girocode.svg", width: 25mm),
    [*Bequem bezahlen* \ Code mit der Banking-App scannen: #d.payment.amount an #d.payment.holder],
  )
}
```

Der Code erscheint, wenn im Programm **GiroCode drucken** eingeschaltet und unter **Einstellungen → Betrieb** eine IBAN eingetragen ist.

## Das muss drin bleiben

- **Der Abschnitt `#pdf.attach(…)`:** Er bettet die E-Rechnungsdaten ein. Ohne ihn nimmt das Programm die Vorlage nicht an.
- **Alle Pflichtangaben:** Anschriften, Steuernummer, Rechnungsnummer, Datum, Leistungszeitraum, Positionen und Steuerbeträge. Ob sie noch auf dem Blatt stehen, prüft das Programm nicht. Sieh dir deshalb die Vorschau genau an.
- **Die Lage des Anschriftfelds:** Sie passt zu Umschlägen mit Fenster.

## Welche Angaben es gibt

In der Vorlage steht `d` für die Daten der Rechnung. Beträge und Datumsangaben sind schon fertig formatiert.

| Angabe | Inhalt |
|---|---|
| `d.title`, `d.number` | Art der Rechnung und Nummer |
| `d.seller.name` | Name deines Betriebs |
| `d.sender_line`, `d.recipient` | Absenderzeile und Anschrift des Kunden |
| `d.info` | Block rechts oben: je Zeile Bezeichnung und Wert |
| `d.intro`, `d.closing` | Einleitungs- und Schlusstext |
| `d.items` | Positionen mit `pos`, `description`, `qty`, `unit`, `price`, `tax`, `total` |
| `d.sums` | Nettosumme und Steuern: je Zeile Bezeichnung und Betrag |
| `d.gross_label`, `d.gross` | Bezeichnung und Endbetrag |
| `d.notes` | Hinweise, zum Beispiel zur Zahlung |
| `d.footer` | die drei Spalten der Fußzeile |
| `d.design.accent`, `d.design.heading` | die Farben aus **Einstellungen → Betrieb** |
| `d.payment` | Zahlungsangaben: `amount`, `due`, `holder`, `iban`, `bic`, `bank`, `reference`; `show` und `girocode` sind wahr oder falsch |
| `d.has_logo`, `d.show_name`, `d.draft` | Logo vorhanden, Betriebsname zeigen, Entwurf |

Dazu gibt es die Bilder `logo.svg` (wenn `d.has_logo` wahr ist) und `girocode.svg` (wenn `d.payment.girocode` wahr ist).

## Wenn etwas nicht klappt

- **„Fehler in der Rechnungsvorlage“:** Oft fehlt eine Klammer oder ein Anführungszeichen. Mach die letzte Änderung rückgängig und versuche es noch einmal.
- **„Die Vorlage bettet die E-Rechnungsdaten nicht ein“:** Der Abschnitt `#pdf.attach(…)` fehlt. Kopiere ihn aus der mitgelieferten Vorlage zurück.
- **Die Farbe auf Mahnungen ändert sich nicht:** Zahlungserinnerungen und Mahnungen haben einen festen Aufbau. Sie verwenden immer die Farben aus **Einstellungen → Betrieb**.
