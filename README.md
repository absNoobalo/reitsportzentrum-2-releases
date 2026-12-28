<p align="center"><img src="bilder/logo.png" width="110" alt="Logo: gezeichneter Pferdekopf"></p>

# Reitsportzentrum 2

![Windows 10 und 11](https://img.shields.io/badge/Windows-10%20%7C%2011-624e42?style=flat-square)
![Linux AppImage](https://img.shields.io/badge/Linux-AppImage-624e42?style=flat-square)
![E-Rechnung ZUGFeRD](https://img.shields.io/badge/E--Rechnung-ZUGFeRD-786350?style=flat-square)
![Sprache Deutsch](https://img.shields.io/badge/Sprache-Deutsch-786350?style=flat-square)
![Programmiert in Rust](https://img.shields.io/badge/Programmiert%20in-Rust-624e42?style=flat-square&logo=rust&logoColor=white)
[![Neueste Version](https://img.shields.io/github/v/release/absNoobalo/reitsportzentrum-2-releases?style=flat-square&label=Version&color=2f7d4f)](../../releases/latest)
![Downloads](https://img.shields.io/github/downloads/absNoobalo/reitsportzentrum-2-releases/total?style=flat-square&label=Downloads&color=2f7d4f)
[![Tests](https://img.shields.io/endpoint?style=flat-square&url=https%3A%2F%2Fraw.githubusercontent.com%2FabsNoobalo%2Freitsportzentrum-2-releases%2Fmain%2Fbadges%2Ftests.json)](#wie-das-programm-geprüft-wird)
[![Sicherheit](https://img.shields.io/endpoint?style=flat-square&url=https%3A%2F%2Fraw.githubusercontent.com%2FabsNoobalo%2Freitsportzentrum-2-releases%2Fmain%2Fbadges%2Fsicherheit.json)](#wie-das-programm-geprüft-wird)
[![E-Rechnung EN 16931](https://img.shields.io/endpoint?style=flat-square&url=https%3A%2F%2Fraw.githubusercontent.com%2FabsNoobalo%2Freitsportzentrum-2-releases%2Fmain%2Fbadges%2Fe-rechnung.json)](#wie-das-programm-geprüft-wird)
[![PDF/A-3](https://img.shields.io/endpoint?style=flat-square&url=https%3A%2F%2Fraw.githubusercontent.com%2FabsNoobalo%2Freitsportzentrum-2-releases%2Fmain%2Fbadges%2Fpdf-a.json)](#wie-das-programm-geprüft-wird)

Rechnungen, Belege, Pensionsverträge und Pferdekaufverträge für Reitställe und Pensionsbetriebe, in einem Programm für Windows und Linux. Die Daten liegen in einem Ordner deiner Wahl. Ein Benutzerkonto ist nicht nötig.

**[Neueste Version herunterladen](../../releases/latest)**

| Dein System | Datei |
|---|---|
| Windows 10 oder 11 (64 Bit) | `Reitsportzentrum-2.exe` |
| Linux (64 Bit), z. B. ab Ubuntu 22.04 | `Reitsportzentrum-2-x86_64.AppImage` |

![Startseite mit offenen Rechnungen, Belegen, Verträgen und der Liste „Zu tun“](bilder/startseite.png)

Die Startseite listet auf, was zu tun ist, zum Beispiel überfällige Rechnungen oder ungeprüfte Belege. Ein Klick auf eine Aufgabe führt zur passenden Stelle im Programm.

## Was das Programm kann

### Rechnungen

- Rechnungen als PDF mit eingebetteten E-Rechnungsdaten (ZUGFeRD)
- Eigene Rechnungsvorlage möglich, etwa mit anderen Farben, anderer Schrift oder QR-Code zum Bezahlen, siehe [Rechnung selbst gestalten](rechnung-gestalten.md)
- Vorschau neben jeder Rechnung: Beim Entwurf ändert sich das Blatt mit jeder Eingabe. Ein Klick darauf öffnet die PDF, darunter lässt sich eine fertige Rechnung drucken. Im schmalen Fenster gibt es dafür Knöpfe
- Pension je Pferd abrechnen: einmal als Dauerrechnung oder für einen beliebigen Zeitraum, bei Ein- und Auszug anteilig
- Einmalige Leistungen wie Hufschmied oder Reitstunde erfassen und später berechnen
- Neue Pensionspreise für mehrere Pferde auf einmal, auch im Voraus
- Zahlungserinnerungen und Mahnungen, per Mail oder gedruckt
- Versand per Mail an Kunden und an DATEV. Übergabe auf Papier lässt sich vermerken
- Fertige Rechnungen zurücknehmen, solange sie noch niemand hat, sonst stornieren

![Rechnungsentwurf mit der Vorschau des fertigen Blatts daneben](bilder/rechnung-vorschau.png)

![Übersicht der Rechnungen mit offenen und überfälligen Beträgen](bilder/rechnungen.png)

<details>
<summary>So sieht eine fertige Rechnung aus</summary>

![Beispielrechnung mit Briefkopf, Positionen und Summen](bilder/beispielrechnung.png)

</details>

### Belege

- Papierbelege stapelweise scannen: Aufgeklebte Trennsticker zeigen dem Programm, wo ein neuer Beleg beginnt
- Schiefe oder auf dem Kopf stehende Seiten werden gerade gerichtet, leere Rückseiten weggelassen. Der Trennsticker verschwindet von der Seite, das Original bleibt erhalten
- Mail-Eingang: Das Programm ruft dein Postfach ab und sammelt PDF-Rechnungen und Fotos aus den Anhängen. Du wählst aus, was ein Beleg ist. Im Postfach wird dabei nichts gelöscht oder verschoben
- Geprüfte Belege per Mail an DATEV senden, auf Wunsch zusammen mit den fertigen Rechnungen

![Einen gescannten Beleg prüfen](bilder/belege-pruefen.png)

![Anhänge aus dem Mail-Postfach als Belege aufnehmen](bilder/mail-eingang.png)

### Verträge

- Pferdepensionsverträge mit den Kunden und Pferden aus den Rechnungen erstellen und drucken
- Eine Schrittleiste zeigt, ob ein Vertrag gedruckt, unterschrieben und in Kraft ist
- Nachträge bei Preisänderungen und Kündigungen; beides wird in die Rechnungen übernommen
- Stallblatt je Pferd mit Notfallnummer und Tierarzt
- Pferdekaufverträge, im Auftrag des Besitzers oder für betriebseigene Pferde
- Leere Verträge zum Ausfüllen von Hand. Ein QR-Code darauf trennt sie beim Einscannen von selbst
- Die Vertragstexte sind nicht enthalten. Du schreibst sie im Programm oder lädst sie aus einer Datei

![Ein laufender Vertrag mit Schrittleiste](bilder/vertraege.png)

![Ein Pferdekaufvertrag im Auftrag, noch als Entwurf](bilder/kaufvertrag.png)

## Was du brauchst

- **Rechner:** Windows 10 oder 11, oder Linux, jeweils 64 Bit.
- **Drucker:** jeder, der auf deinem Rechner schon druckt. Das Programm druckt über das Betriebssystem auf dem Standarddrucker. Für die Trennsticker brauchst du Etikettenbögen vom Typ Avery L7120-25.
- **Scanner (nur für Belege):** ein Scanner oder Multifunktionsgerät im selben Netzwerk wie der Rechner, per WLAN oder Kabel, das den Standard eSCL beherrscht. Hersteller nennen das oft „AirScan“ oder „Mopria Scan“. Über USB angeschlossene Scanner erkennt das Programm nicht. Ohne Scanner lassen sich nur PDF-Dateien und Fotos aufnehmen.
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
4. In **Verträge** unter **Vertragstexte** deine Texte schreiben oder aus einer Datei laden.
5. Für den Mailversand unter **Einstellungen → Mail** dein Mailkonto eintragen.

Jede Funktion ist im Programm unter **Hilfe** beschrieben, mit Bildern und einer Suche. Das „?“ oben rechts führt zur Anleitung der Seite, auf der du gerade bist.

## Deine Daten

- Rechnungen, Belege und Verträge liegen in dem Ordner, den du gewählt hast.
- Das Programm geht nur ins Internet, um nach neuen Versionen zu suchen und um über dein eigenes Mailkonto Mails zu senden oder abzurufen. Die automatische Suche nach Versionen lässt sich abschalten.
- Das Mailpasswort liegt im Schlüsselspeicher deines Systems, nicht in den Programmdaten.
- **Jetzt sichern …** auf der Startseite schreibt alle Daten in eine ZIP-Datei. Lege sie regelmäßig auf einen USB-Stick oder ein anderes Laufwerk.

## Aktualisieren

Gibt es eine neue Version, steht das im Programm links unten. Installieren kannst du sie unter **Einstellungen → Updates**. Macht sie Probleme, führt **Vorherige Version** dort wieder zurück.

## Wie das Programm geprüft wird

Vor jeder Version laufen diese Prüfungen automatisch. Fällt eine durch, erscheint die Version nicht.

- **Tests:** rund 200 automatische Tests, unter anderem für Beträge, Steuern und die Datensicherung.
- **Start unter Windows:** Die fertige Datei wird dort einmal wirklich gestartet.
- **Sicherheit:** Alle verwendeten Bibliotheken werden mit der öffentlichen Liste bekannter Sicherheitslücken [RustSec](https://rustsec.org) abgeglichen.
- **E-Rechnung und PDF/A-3:** Musterrechnungen werden mit [Mustang](https://www.mustangproject.org), einem freien Prüfprogramm für ZUGFeRD, gegen die europäische Norm EN 16931 und das Archivformat PDF/A-3 geprüft.

## Hinweise

- Das Programm ersetzt keine Steuer- oder Rechtsberatung. Prüfe Rechnungen vor dem Fertigstellen und lass deine Vertragstexte anwaltlich ansehen.
- Alle Namen, Pferde, Anschriften und Beträge in den Bildern sind erfunden.
- DATEV ist eine Marke der DATEV eG. Das Programm steht in keiner Verbindung zu DATEV.

Das Programm ist kostenlos und darf unverändert weitergegeben werden. Die genauen Bedingungen stehen in [LICENSE](LICENSE), die Lizenzen der verwendeten Bibliotheken und Schriften im Programm unter **Hilfe → Über das Programm**.
