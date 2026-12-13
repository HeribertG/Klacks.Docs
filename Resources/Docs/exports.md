# Periodenabschluss & Export

## Übersicht
Bevor Arbeitszeiten exportiert werden können (für Lohnbuchhaltung, ERP oder Kundenabrechnung), muss die betroffene Periode über den **Periodenabschluss** (`/workplace/period-closing`) versiegelt werden. Erst danach ist ein Eintrag exportierbar (`LockLevel == Closed`).

Der Export ist ein **Leistungsnachweis** (Proof-of-Service), keine Rechnung — die Preisbildung übernimmt die nachgelagerte Buchhaltungssoftware.

## Zwei Export-Wege

### Bestellungs-Export ("Bestellungen")
Bezieht sich auf eine oder mehrere versiegelte Bestellungen (SealedOrder). Der Export sammelt automatisch alle zugehörigen Einträge, auch wenn die Bestellung zwischenzeitlich umbenannt oder in mehrere Teile aufgesplittet wurde.

| Format | Verwendung |
|--------|-----------|
| CSV | Flache Tabelle, ein Eintrag pro Zeile |
| JSON | Hierarchisch, für Systemintegration |
| XML | Strukturiert, für Systemintegration |
| DATEV | Deutsche Buchhaltung (Buchungsstapel) |
| BMD | Österreichische Buchhaltung |
| Weitere | SIE 4B (Schweden), OMEGA (Slowakei), PANTHEON (Kroatien/Slowenien), MOVEIN (Israel), Zoho Books (VAE) |

### Mitarbeiterstunden-Export ("Employee")
Stunden/Spesen/Pausen pro Mitarbeiter für einen Zeitraum, unabhängig von einzelnen Bestellungen. Für Lohn-Exporte zusätzlich länderspezifische Formate wählbar (z.B. AbaConnect, KLARA und Banana für die Schweiz, PAXml für Schweden, POHODA für Tschechien, BrightPay für Irland/UK, DATEV-LuG für Deutschland, Merit Palk für Estland, WinMENTOR für Rumänien, Logo Bordro für die Türkei, und weitere).

KLARA bietet keinen Dateiimport für Lohndaten. Der KLARA-Export ist deshalb eine Liste je Mitarbeiter, Monat und Lohnart, deren Werte in KLARA übertragen werden.

Banana (Schweiz) führt keine Lohnbuchhaltung. Der Banana-Export ist eine Datei für die Banana-Zeiterfassung: eine ZIP-Datei mit einer tabulatorgetrennten Datei je Mitarbeiter und Kalenderjahr (Arbeitszeit, Zuschläge als Zeit, Absenzen in den Spalten Krankheit, Ferien, Dienst, Andere). Welche Absenzart in welche Spalte geht, legt ein Administrator in der Formatkorrektur für Banana fest (Werte `Sick`, `Holiday`, `Service`, `Other`). Die Datei ist nach Herstellerdokumentation gebaut, der Import in Banana ist noch nicht bestätigt.

## KLARA: direkt senden (nicht live geprüft)
Zusätzlich zur Liste kann ein Administrator die Werte direkt an KLARA senden: Seite Periodenabschluss, Karte "KLARA Lohn – direkt senden". Gesendet werden Stunden und Tage ganzer, abgeschlossener Kalendermonate als Mengen auf die offenen KLARA-Lohnabrechnungen, nie Beträge.

- **Einstellungen** (einmalig): KLARA-API-Schlüssel (wird verschlüsselt gespeichert und nie wieder angezeigt, nur "gespeichert / nicht gespeichert"), das KLARA-Feld mit der Klacks-Personalnummer und je Quelle (gearbeitete Stunden, Zuschlagsstunden, jede Absenz) ein KLARA-Lohnartencode mit Einheit. "Verbindung testen" liest nur die Mitarbeiterliste.
- **Monat senden**: zuerst ein Trockenlauf. Er zeigt jede Zeile je Person, gesperrte Zeilen mit Grund und Zeilen, für die die CSV-Liste schon exportiert wurde. Gesendet wird erst nach ausdrücklicher Bestätigung, nie automatisch. Das Ergebnis nennt je Zeile gesendet, abgelehnt, unsicher oder nicht gesendet.
- **Offene Sendungen**: Bei einer Zeitüberschreitung ist eine Zeile "unsicher" und sperrt neue Sendungen. Zuerst die Abrechnung in KLARA prüfen, dann mit Notiz festhalten, ob die Position in KLARA vorhanden ist.
- **Nachträge** werden nie gesendet: dafür die CSV-Liste nutzen und in KLARA von Hand korrigieren.

Die Anbindung beruht nur auf der öffentlichen KLARA-Dokumentation und wurde noch nie gegen ein echtes KLARA geprüft; KLARA hat keine Testumgebung. Jede gesendete Position steht sofort in der echten Lohnabrechnung. Auf dem öffentlichen Playground ist die Anbindung abgeschaltet.

## Format-Verwaltung
Welche zusätzlichen Formate sichtbar sind, legt ein Administrator zentral fest (Settings). CSV/JSON/XML für Bestellungen sind immer verfügbar; alle anderen Formate müssen freigeschaltet werden.

## Hinweis "nicht live geprüft"
Kein Exportformat wurde bisher mit einem echten Import im Zielprogramm geprüft; alle sind nach Herstellerdokumentation gebaut (bzw. eigene Klacks-Formate). Deshalb zeigt Klacks überall, wo ein Format gewählt wird (die drei Export-Reiter im Periodenabschluss, die Karte Export-Formate und die Formatkorrektur in den Settings), den Hinweis "Dieser Export wurde noch nie mit einem echten Import im Zielprogramm geprüft. Bitte prüfe die Datei vor dem ersten produktiven Einsatz." Der Hinweis blockiert nichts, der Export läuft trotzdem. Das gilt insbesondere für KLARA und Banana. Ein Format verliert den Hinweis erst, wenn ein echter Import im Zielprogramm dokumentiert ist (technisch: `ExportVerificationConstants.LiveVerifiedFormatKeys` in Klacks.Api).

## Voraussetzung: Periodenabschluss
Der Export greift ausschliesslich auf abgeschlossene (versiegelte) Perioden zu. Eine offene Periode liefert keine oder unvollständige Export-Daten — zuerst im Periodenabschluss-Bereich die betroffene Periode versiegeln.

## Siehe auch
- `klacks://docs/shifts` — Schichtplanung
- `klacks://docs/general` — Navigation und Rollen
