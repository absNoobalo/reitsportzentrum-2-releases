<p align="center"><img src="bilder/logo.png" width="110" alt="Logo: gezeichneter Pferdekopf"></p>

# Reitsportzentrum 2

![Windows 10 und 11](https://img.shields.io/badge/Windows-10%20%7C%2011-624e42?style=flat-square)
![Linux AppImage](https://img.shields.io/badge/Linux-AppImage-624e42?style=flat-square)
![E-Rechnung ZUGFeRD](https://img.shields.io/badge/E--Rechnung-ZUGFeRD-786350?style=flat-square)
![Sprache Deutsch](https://img.shields.io/badge/Sprache-Deutsch-786350?style=flat-square)
![Programmiert in Rust](https://img.shields.io/badge/Programmiert%20in-Rust-624e42?style=flat-square&logo=rust&logoColor=white)
<!-- Nach der ersten öffentlichen Version einschalten (diese Zeile und die letzte entfernen):
[![Neueste Version](https://img.shields.io/github/v/release/absNoobalo/reitsportzentrum-2-releases?style=flat-square&label=Version&color=2f7d4f)](../../releases/latest)
![Downloads](https://img.shields.io/github/downloads/absNoobalo/reitsportzentrum-2-releases/total?style=flat-square&label=Downloads&color=2f7d4f)
[![Tests](https://img.shields.io/endpoint?style=flat-square&url=https%3A%2F%2Fraw.githubusercontent.com%2FabsNoobalo%2Freitsportzentrum-2-releases%2Fmain%2Fbadges%2Ftests.json)](#wie-das-programm-geprüft-wird)
[![Sicherheit](https://img.shields.io/endpoint?style=flat-square&url=https%3A%2F%2Fraw.githubusercontent.com%2FabsNoobalo%2Freitsportzentrum-2-releases%2Fmain%2Fbadges%2Fsicherheit.json)](#wie-das-programm-geprüft-wird)
[![E-Rechnung EN 16931](https://img.shields.io/endpoint?style=flat-square&url=https%3A%2F%2Fraw.githubusercontent.com%2FabsNoobalo%2Freitsportzentrum-2-releases%2Fmain%2Fbadges%2Fe-rechnung.json)](#wie-das-programm-geprüft-wird)
[![PDF/A-3](https://img.shields.io/endpoint?style=flat-square&url=https%3A%2F%2Fraw.githubusercontent.com%2FabsNoobalo%2Freitsportzentrum-2-releases%2Fmain%2Fbadges%2Fpdf-a.json)](#wie-das-programm-geprüft-wird)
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

## Was du brauchst

- **Rechner:** Windows 10 oder 11, oder Linux, jeweils 64 Bit.
- **Drucker:** jeder, der auf deinem Rechner schon druckt. Das Programm druckt über das Betriebssystem auf dem Standarddrucker. Für die Trennsticker brauchst du Etikettenbögen vom Typ Avery L7120-25.
- **Scanner (nur für Belege):** ein Scanner oder Multifunktionsgerät im selben Netzwerk wie der Rechner, per WLAN oder Kabel, das den Standard eSCL beherrscht. Er heißt oft auch „AirScan“ oder „Mopria Scan“, die meisten neueren Geräte können das. Über USB angeschlossene Scanner erkennt das Programm nicht. Ganz ohne Scanner nimmst du PDF-Rechnungen und Fotos auf.
- **Mailkonto (nur für den Versand):** ein Konto mit SMTP-Zugang, für den Mail-Eingang auch mit IMAP. Konten von Microsoft (Outlook.com, Microsoft 365) lassen die Anmeldung mit Passwort meist nicht mehr zu.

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

## Deine Daten

- Rechnungen, Belege und Verträge liegen in dem Ordner, den du gewählt hast.
- Das Programm geht nur ins Internet, um nach neuen Versionen zu suchen und um über dein eigenes Mailkonto Mails zu senden oder abzurufen. Die automatische Suche nach Versionen lässt sich abschalten.
- Das Mailpasswort liegt im Schlüsselspeicher deines Systems, nicht in den Programmdaten.
- **Sichere regelmäßig:** **Jetzt sichern …** auf der Startseite schreibt alles in eine ZIP-Datei. Lege sie auf einen USB-Stick oder ein anderes Laufwerk.

## Aktualisieren

Gibt es eine neue Version, steht das im Programm links unten. Installieren kannst du sie unter **Einstellungen → Updates**. Macht sie Probleme, führt **Vorherige Version** dort wieder zurück.

## Wie das Programm geprüft wird

Vor jeder Version laufen diese Prüfungen automatisch. Fällt eine durch, erscheint die Version nicht.

- **Tests:** über 100 automatische Tests, zum Beispiel für Beträge, Steuern und Datensicherung, unter Windows und Linux.
- **Sicherheit:** Alle verwendeten Bibliotheken werden mit der öffentlichen Liste bekannter Sicherheitslücken [RustSec](https://rustsec.org) abgeglichen.
- **E-Rechnung und PDF/A-3:** Das unabhängige Programm [Mustang](https://www.mustangproject.org) prüft Musterrechnungen gegen die europäische Norm EN 16931 und das Archivformat PDF/A-3. Geprüft wird die mitgelieferte Vorlage, nicht deine eigene.

## Gut zu wissen

- Das Programm ersetzt keine Steuer- oder Rechtsberatung. Prüfe Rechnungen vor dem Festschreiben und lass deinen Vertragstext anwaltlich ansehen.
- Alle Namen, Pferde, Anschriften und Beträge in den Bildern sind erfunden.
- DATEV ist eine Marke der DATEV eG. Das Programm steht in keiner Verbindung zu DATEV.

Das Programm ist kostenlos und darf unverändert weitergegeben werden. Die genauen Bedingungen stehen in [LICENSE](LICENSE), die Lizenzen der verwendeten Bibliotheken und Schriften im Programm unter **Hilfe → Über das Programm**.
