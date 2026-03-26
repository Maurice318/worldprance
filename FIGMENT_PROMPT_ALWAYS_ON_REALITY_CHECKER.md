# Always-on Reality Checker – Figment Prompt

Der folgende Prompt ist direkt für Figment nutzbar (Copy/Paste):

```text
Erstelle eine mobile App (iOS und Android) mit dem Namen „Always-on Reality Checker“. Ziel der App ist es, visuelle und textuelle Inhalte in Echtzeit zu analysieren und deren Glaubwürdigkeit anhand von Quellen, Kontext und Manipulationsindikatoren zu bewerten.

Die App besteht aus zwei Hauptmodi:
1. Always-on-Modus (Live-Analyse)
2. Upload-Modus (manuelle Prüfung von Bildern und Videos)

Funktionale Anforderungen:

Always-on-Modus:
Die App läuft im Hintergrund und analysiert kontinuierlich den sichtbaren Screen-Inhalt des Nutzers mittels Screen-Overlay-Technologie. Inhalte aus Social Media Apps, Webseiten, Videos und Livestreams werden erkannt und verarbeitet.

Implementiere:
- Screen Capture oder OS-kompatibles Overlay-System
- Frame-by-Frame Analyse bei Video-Content
- Echtzeit-Verarbeitung mit minimaler Latenz

Extrahiere aus dem Screen:
- Text (OCR): Headlines, Untertitel, Kommentare, eingeblendeter Text
- Visuelle Elemente: Gesichter, Orte, Logos, Szenen (z. B. Krieg, Polizei, Katastrophen)

Claim-Engine:
Analysiere alle extrahierten Daten und identifiziere automatisch die zentrale Aussage (Claim).

Strukturiere jeden Claim in:
- Subjekt
- Aussage
- Kontext
- Zeitpunkt

Beispiel:
Input: „Das ist gerade in Berlin passiert“
Output: Ort = Berlin, Zeit = aktuell, Ereignis = Vorfall (unspezifisch)

Verifikations-Engine:
1. Quellenabgleich:
Vergleiche Claims mit vertrauenswürdigen Nachrichtenquellen und Datenbanken.
Priorisiere:
- Nachrichtenagenturen
- Faktencheck-Organisationen
- Offizielle Statements

Bewerte:
- Bestätigt
- Unbestätigt
- Widersprüchlich

2. Reverse Media Check:
Vergleiche Bilder und Videos mit bestehenden Datenbanken.
Erkenne:
- Reuploads
- Alte Inhalte
- Veränderte Versionen

3. Manipulationsanalyse:
Erkenne mögliche Deepfakes oder Bearbeitungen durch:
- Frame-Inkonsistenzen
- Unnatürliche Bewegungen
- Audio-/Lippensynchronisationsfehler
- Bildartefakte

4. Kontext-Check:
Vergleiche:
- Zeitstempel vs. behaupteter Zeitpunkt
- Ort vs. tatsächliche Herkunft
- Caption vs. realer Inhalt

Scoring-System:
Berechne einen Vertrauens-Score von 0 bis 100.

Kategorien:
- 70-100: bestätigt
- 40-69: unklar
- 0-39: fragwürdig
- Sonderfall: irreführend (echtes Material, falscher Kontext)

UX/UI Anforderungen:

Overlay im Always-on-Modus:
- Kleines, nicht störendes Icon auf dem Screen
- Farbcodierung:
  - Grün = bestätigt
  - Gelb = unklar
  - Rot = fragwürdig

Interaktion:
Beim Tippen öffnet sich eine Detailansicht mit:
- Quellenübersicht
- Begründung der Bewertung
- Analyse der einzelnen Faktoren
- Zeitliche Einordnung

Upload-Modus (NEU – wichtig):

Erstelle eine separate Funktion, in der Nutzer Bilder oder Videos hochladen können.

Features:
- Upload von Bildern (JPEG, PNG) und Videos (MP4)
- Drag-and-drop oder Galerie-Auswahl
- Sofortige Analyse nach Upload

Analyse im Upload-Modus:
- OCR auf Bild
- Objekterkennung
- Reverse Image Search
- Deepfake-/Manipulationsanalyse
- Kontextabgleich
- Claim-Extraktion

Ergebnisanzeige:
- Score
- Kategorie (bestätigt, unklar, fragwürdig, irreführend)
- Gefundene Quellen
- Hinweise auf mögliche Manipulation
- Vergleich mit ähnlichen Inhalten im Netz

Lernsystem:
Implementiere ein adaptives System, das:
- bevorzugte Quellen des Nutzers berücksichtigt
- Interessen erkennt
- wiederkehrende Fake-Muster identifiziert
- bekannte Fake-Accounts oder Narrative erkennt

Technische Anforderungen:
- Skalierbare Backend-Architektur (Cloud-basiert)
- API-Anbindung an externe Datenquellen
- Echtzeit-Datenverarbeitung
- Datenschutzkonforme Verarbeitung (keine unnötige Speicherung sensibler Daten)

Performance:
- Niedrige Latenz
- Optimierter Energieverbrauch im Always-on-Modus

Systemgrenzen (transparent kommunizieren):
- Begrenzter Zugriff auf Plattformdaten
- Breaking News oft nicht sofort verifizierbar
- Satire und Ironie schwer erkennbar
- Wahrheit kann mehrdeutig sein

Ziel der App:
Nicht absolute Wahrheit liefern, sondern eine evidenzbasierte Einschätzung, wie wahrscheinlich ein Inhalt korrekt ist.
```

