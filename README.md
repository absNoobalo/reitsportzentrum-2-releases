<p align="center"><img src="bilder/logo.png" width="110" alt="Logo: gezeichneter Pferdekopf"></p>

# Reitsportzentrum 2

![Windows 10 und 11](https://img.shields.io/badge/Windows-10%20%7C%2011-624e42?style=flat-square)
![Linux AppImage](https://img.shields.io/badge/Linux-AppImage-624e42?style=flat-square)
![E-Rechnung ZUGFeRD](https://img.shields.io/badge/E--Rechnung-ZUGFeRD-786350?style=flat-square)
![Sprache Deutsch](https://img.shields.io/badge/Sprache-Deutsch-786350?style=flat-square)
<!-- Nach der ersten öffentlichen Version einschalten (diese Zeile und die letzte entfernen):
[![Neueste Version](https://img.shields.io/github/v/release/absNoobalo/reitsportzentrum-2-releases?style=flat-square&label=Version&color=2f7d4f)](../../releases/latest)
![Downloads](https://img.shields.io/github/downloads/absNoobalo/reitsportzentrum-2-releases/total?style=flat-square&label=Downloads&color=2f7d4f)
-->

Rechnungen, Belege und Pferdepensionsverträge für Reitställe und Pensionsbetriebe, in einem Programm für Windows und Linux. Deine Daten bleiben auf deinem Rechner, ein Benutzerkonto brauchst du nicht.

**[Neueste Version herunterladen](../../releases/latest)**

| Dein System | Datei |
|---|---|
| Windows 10 oder 11 (64 Bit) | `Reitsportzentrum-2.exe` |
| Linux (64 Bit), z. B. ab Ubuntu 22.04 | `Reitsportzentrum-2-x86_64.AppImage` |

![Startseite mit offenen Rechnungen, Belegen, Verträgen und der Liste „Heute zu tun“](bilder/startseite.png)

Die Startseite zeigt, was ansteht: überfällige Rechnungen, ungeprüfte Belege, fehlende Unterschriften. Ein Klick auf „Öffnen“ führt direkt zur passenden Stelle.

## Was das Programm kann

### Rechnungen

- Rechnungen als PDF mit eingebetteten E-Rechnungsdaten (ZUGFeRD)
- Aussehen der Rechnung anpassbar: Farben, Schrift, Aufbau, QR-Code zum Bezahlen. Wie das geht, zeigt die Anleitung **[Rechnung selbst gestalten](rechnung-gestalten.md)**
- Monatsabrechnung für alle Pferde auf einmal, bei Ein- und Auszug tagesgenau
- Dauerrechnungen, Zahlungserinnerungen und Mahnungen
- Versand per Mail an Kunden und an DATEV
- Jahresauswertung mit CSV-Export für die Steuerberatung

![Übersicht der Rechnungen mit offenen und überfälligen Beträgen](bilder/rechnungen.png)

<details>
<summary>So sieht eine fertige Rechnung aus</summary>

Die mitgelieferte Vorlage ist bewusst schlicht. Mit einer eigenen Vorlage sieht die Rechnung so aus, wie du sie haben willst: [Rechnung selbst gestalten](rechnung-gestalten.md).

![Beispielrechnung mit Briefkopf, Positionen und Summen](bilder/beispielrechnung.png)

</details>

### Belege

- Papierbelege stapelweise scannen: Aufgeklebte Trennsticker zeigen dem Programm, wo ein neuer Beleg beginnt
- Schiefe oder auf dem Kopf stehende Seiten werden gerade gerichtet, leere Rückseiten weggelassen
- PDF-Rechnungen und Fotos aus dem Mail-Postfach holen
- Geprüfte Belege per Mail an DATEV senden

![Einen gescannten Beleg prüfen](bilder/belege-pruefen.png)

![Anhänge aus dem Mail-Postfach als Belege aufnehmen](bilder/mail-eingang.png)

### Verträge

- Pferdepensionsverträge mit den Kunden und Pferden aus den Rechnungen erstellen und drucken
- Preisänderungen als Nachtrag und Kündigungen, die Rechnungen übernimmt beides
- Stallblatt je Pferd mit Notfallnummer und Tierarzt
- Dein eigener Vertragstext: Das Programm bringt keinen mit, du schreibst ihn selbst oder importierst ihn

![Ein fertiger Vertrag, dessen Unterschrift noch fehlt](bilder/vertraege.png)

## Starten

Eine Installation ist nicht nötig. Lege die Datei in einen Ordner, in dem sie bleiben kann.

### Windows

1. `Reitsportzentrum-2.exe` herunterladen und doppelklicken.
2. Meldet Windows „Der Computer wurde durch Windows geschützt“, dann **Weitere Informationen** und **Trotzdem ausführen** wählen. Die Meldung kommt, weil das Programm nicht digital signiert ist. Lade es deshalb nur von dieser Seite herunter.

### Linux

1. `Reitsportzentrum-2-x86_64.AppImage` herunterladen.
2. Rechtsklick auf die Datei, **Eigenschaften**, und das Ausführen erlauben. Im Terminal geht es so:
   ```
   chmod +x Reitsportzentrum-2-x86_64.AppImage
   ```
3. Doppelklicken. Mit **Einstellungen → Allgemein → Ins Programm-Menü aufnehmen** steht es danach auch im Programm-Menü.

## Die ersten Schritte

1. Beim ersten Start den Ordner für deine Daten wählen.
2. Unter **Einstellungen → Betrieb** Name, Anschrift, Steuernummer, Bankverbindung und Logo eintragen.
3. In **Rechnungen** Kunden und Pferde anlegen.
4. In **Verträge** unter **Standardtext** deinen Vertragstext eintragen oder importieren.
5. Für den Mailversand unter **Einstellungen → Mail an DATEV** dein Mailkonto eintragen.

Eine ausführliche Anleitung steht im Programm unter **Hilfe**.

**Zum Scannen** brauchst du ein Gerät im selben Netzwerk, das eSCL unterstützt (oft „AirScan“ genannt). Ohne Scanner kannst du PDF-Dateien aufnehmen.

## Deine Daten

- Rechnungen, Belege und Verträge liegen in dem Ordner, den du gewählt hast.
- Das Programm geht nur ins Internet, um nach neuen Versionen zu suchen und um über dein eigenes Mailkonto Mails zu senden oder abzurufen. Die automatische Suche nach Versionen lässt sich abschalten.
- Das Mailpasswort liegt im Schlüsselspeicher deines Systems, nicht in den Programmdaten.
- **Sichere regelmäßig:** **Jetzt sichern …** auf der Startseite schreibt alles in eine ZIP-Datei. Lege sie auf einen USB-Stick oder ein anderes Laufwerk.

## Aktualisieren

Gibt es eine neue Version, steht das im Programm links unten. Installieren kannst du sie unter **Einstellungen → Updates**. Macht sie Probleme, führt **Vorherige Version** dort wieder zurück.

## Gut zu wissen

- Das Programm ersetzt keine Steuer- oder Rechtsberatung. Prüfe Rechnungen vor dem Festschreiben und lass deinen Vertragstext anwaltlich ansehen.
- Alle Namen, Pferde, Anschriften und Beträge in den Bildern sind erfunden.
- DATEV ist eine Marke der DATEV eG. Das Programm steht in keiner Verbindung zu DATEV.

Alle Rechte vorbehalten. Die Lizenzen der verwendeten Bibliotheken und Schriften stehen im Programm unter **Hilfe**.
