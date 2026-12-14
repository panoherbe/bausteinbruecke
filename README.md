# Bausteinbrücke

**Bausteine eines Entwicklungsprojekts nach SysML v2 übersetzen und an KI-Assistenz, Modellverwaltung und
Wissensgraph übergeben, ohne dass etwas still verloren geht.** Nach jedem Lauf sagt ein Bericht für jede einzelne
Angabe, ob sie übernommen, umgewandelt, nicht abbildbar oder eine offene Referenz ist. Der Prototyp läuft heute.

**[▶ Vorführung im Browser öffnen](https://www.panoherbe.com/projekte/bausteinbruecke)** (ohne Installation) ·
[Video herunterladen (MP4)](medien/rundgang.mp4) · [Untertitel zum Nachlesen](medien/UNTERTITEL.md) · [Messbericht](nachweis/2026-11-13/BERICHT.md)

![Rundgang: Baustein übersetzen, im Werkzeug prüfen, Bericht, neue Version, drei Werkzeuge, Störung](medien/rundgang.gif)

*Rundgang, 85 s, ohne Ton. Gezeigt wird die Vorführung mit den Ergebnissen des Messlaufs vom 13.11.2026. Das Video zeigt den Stand von damals, als der Code noch offen war; heute ist dieses Repository eine Demo-Version.*

> **Demo-Version.** Dieses Repository zeigt Bilder, Messwerte und Prüfprotokolle des Prototyps. Der Quellcode ist nicht Teil der Demo-Version. Fassungen bis einschließlich Commit `c6137e8` stehen unter AGPL-3.0-only und bleiben unter dieser Lizenz; ab dem Commit „Demo-Version“ (14.12.2026) gilt: alle Rechte vorbehalten.
> **Vorführung und Einsicht im Termin für Verwaltungen, Vergabestellen und Partner auf Anfrage:** [kontakt@panoherbe.com](mailto:kontakt@panoherbe.com).

## Was Sie hier prüfen können

| Was ein Integrationsprojekt braucht | läuft im Prototyp (gemessen am 13.11.2026) |
|---|---|
| Bausteine nach SysML v2 bringen, mit **einer Regel je Bausteintyp** statt je Werkzeug | 6 Bausteine aus zwei Demonstratoren (Roboterarm, Flurförderfahrzeug); das Ergebnis ist in der offiziellen SysML-v2-Software der OMG gültig |
| **Nichts geht still verloren** | Der Bericht nennt jede der 101 Angaben mit Grund; nach dem Rückweg aus dem Werkzeug sind **99 von 99 Angaben** wieder da |
| **Identität und Versionen** über Werkzeuggrenzen | Version 1.2.0 → 1.3.0: genau die zwei geänderten Werte und der neue Zustand erkannt, nichts weggefallen. Das Werkzeug vergibt beim Einlesen neue interne Kennungen (nur 15 von 568 gleich); darum trägt die Brücke Baustein-ID und Version selbst |
| **Drei Anschlüsse** auf einem gemeinsamen Kern | KI-Assistenz (REST/JSON), Modellverwaltung (Stände mit Vorgänger), Wissensgraph (RDF, vor dem Senden mit SHACL geprüft) |
| **Störungen** werden sichtbar statt still (gegen nachgebildete Werkzeuge) | Werkzeug fällt aus → „offen“ im Protokoll, der nächste Lauf holt nach; Antwort geht verloren → **0 Dubletten**; paralleler Stand → Konflikt, nichts überschrieben; unbekannter Begriff → abgelehnt mit Grund |
| **Wiederholbare Tests** | 14 automatische Tests in 7,8 s, darunter das Testszenario „eine Bausteinänderung erreicht alle Werkzeuge“ |
| **Bewertung für kleine und mittlere Unternehmen** | abgeleiteter Bausteintyp: 7 Zeilen Regel; neue Gegenstelle: ein Adapter mit 12–16 Zeilen; keine Lizenzgebühr je Arbeitsplatz, Fremdbausteine offen, Nutzungsrechte mit dem Auftrag; Wachstum bis 600 Bausteine gemessen (vervielfältigt, also simuliert) |

## So funktioniert es

```
Bausteinbeschreibung (YAML, je Baustein und Version)
   │  Regel je Bausteintyp (eine kurze Datei)
   ▼
SysML v2 (Textnotation) ── Prüfung in der OMG-Pilotimplementierung ── Rückweg: jede Angabe im JSON-Export wiederfinden
   │                                                                     │
   ▼                                                                     ▼
gemeinsamer Kern: Prüfung vor dem Senden · Schlüssel gegen Dubletten · Wiederholung · Protokoll · Ampel
   │                         │                              │
   ▼                         ▼                              ▼
KI-Assistenz     Modellverwaltung        Wissensgraph
REST/JSON               Stände mit Vorgänger           RDF + SHACL
```

**Bericht:** Jede Angabe landet in genau einer von vier Spalten. *Übernommen* steht unverändert im Modell.
*Umgewandelt* steht im Modell, aber in anderer Form, mit Regel und Grund (Beispiel: eine Einheit ohne Gegenstück in
der Einheitenbibliothek). *Nicht abbildbar* bleibt in der Quelle, mit Grund (Beispiel: eine CAD-Datei).
*Offene Referenz* verweist auf etwas, das es im Ziel noch nicht gibt (Beispiel: eine Anforderung, die im
Anforderungsstand fehlt); sie wird gemeldet, nie erfunden.

**Ampel je Lauf:** grün, wenn alles übertragen ist; gelb, wenn alles da ist, aber mit gemeldeten Hinweisen; rot, wenn
mindestens ein Vorgang offen ist. Ein halbes Ergebnis zählt nie als Erfolg.

## Was der Prototyp noch nicht ist

- Die drei Werkzeuge sind **nachgebildet**. In einem Projekt treten die echten Zugänge an ihre Stelle; der Kern bleibt,
  die Adapter werden an die vereinbarten Schnittstellen angepasst.
- Die Bausteine, Anforderungen und Begriffe sind **erfunden**. Die Regeln decken die Felder dieser Beispiele ab.
- Es gibt keinen Rückweg vom Werkzeug in die Quelle, keine Anmeldung und keine Rechteverwaltung.
- Gemessen ist auf einem Kleinrechner, nicht auf einem echten PLM- oder Graph-System.

## Lizenz

© 2026 Panagiotis Herbe, alle Rechte vorbehalten ([`LICENSE`](LICENSE)). Diese Demo-Version ist nicht unter einer offenen Lizenz veröffentlicht; Nutzung und Betrieb nur mit Vertrag. Fassungen bis einschließlich Commit `c6137e8` stehen unter AGPL-3.0-only und bleiben unter dieser Lizenz. Fremde Bestandteile behalten ihre eigene Lizenz: OMG SysML v2 Pilot Implementation (EPL-2.0).

Panagiotis Herbe · [panoherbe.com](https://panoherbe.com) · [kontakt@panoherbe.com](mailto:kontakt@panoherbe.com)
