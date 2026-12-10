# Hänsel und Gretel im Geodatenwald – Oracle Spatial Grundlagen

Folien, Datenbankskripte und Begleitmaterial zum Vortrag auf der DOAG 2026 Konferenz + Ausstellung in Nürnberg.
Alles läuft lokal: eine eigene Oracle-Datenbank mit ORDS, ein kleiner Webserver und ein Browser genügen.

- **Vortrag:** Donnerstag, 19.11.2026, DOAG 2026, Nürnberg
- **Vortragende:** Knut Göttling (Enignum AI), Karin Patenge (Oracle Global Services Germany)
- **Format:** Standard Session (45 Min.), Einstieg, Schwerpunkt Coding

## Abstract

Hänsel und Gretel haben sich im Wald verlaufen. Wo befinden sie sich? Wie finden sie den Weg nach Hause? Liegt das
Hexenhaus noch im Wald oder bereits auf der Lichtung? Und wie findet man all diese Informationen schnell und
zuverlässig? Anhand des bekannten Märchens von Hänsel und Gretel führen wir durch die Grundlagen der
Geodatenverarbeitung in Oracle 26ai. Die Geschichte dient dabei als roter Faden, um zentrale Konzepte der räumlichen
Datenverarbeitung anschaulich und praxisnah zu vermitteln. Wir betrachten, wie die reale Welt in Geodaten modelliert
wird – von Punkten über Linien bis hin zu Flächen. Dabei lernen wir die wichtigsten Geometrietypen kennen und zeigen,
wie räumliche Objekte in Oracle gespeichert werden. Anschließend werfen wir einen Blick auf typische räumliche
Fragestellungen: Welche Objekte liegen in der Nähe? Befindet sich ein Objekt innerhalb einer Fläche? Wie lassen sich
Entfernungen berechnen? Darüber hinaus erläutern wir die Bedeutung von Koordinatensystemen und SRIDs und zeigen, warum
räumliche Indizes für die performante Verarbeitung großer Datenmengen unverzichtbar sind. Der Vortrag richtet sich an
Entwickler, Datenbankadministratoren, Architekten und alle, die einen verständlichen Einstieg in die Welt der Geodaten
mit Oracle suchen. Vorkenntnisse im Bereich GIS oder Oracle Spatial sind nicht erforderlich.

**Keywords:** Geodaten, GIS, Oracle Spatial, SDO_GEOMETRY, Spatial Index, Karten, Koordinatensysteme, SRID, APEX Maps,
Spatial Queries, Geometrien

## Inhalt

```
Vortrag/
├── Folien.html            -- Folien als lokale Webseite; Karten und Abfrageergebnisse kommen live per ORDS
├── Folien.pdf             -- dieselben Folien als PDF mit eingefrorenen Ergebnissen, ohne Datenbank lesbar
├── start.cmd              -- Windows: startet den lokalen Webserver und öffnet die Folien
└── assets/                -- Fotos, Szenenbilder und Erzählerstimme der Folien (ohne Internetzugriff lauffähig)
Datenbank/
├── 00_zuruecksetzen.sql   -- als DBA: löscht den Benutzer DOAG_SPATIAL samt allen Objekten
├── 01_benutzer.sql        -- als DBA: legt den Benutzer DOAG_SPATIAL an (fragt das Kennwort ab)
├── pa_geo.pck             -- Package mit der zentralen Toleranz
├── 02_tabellen.sql        -- Tabellen ort, weg, flaeche, baum, land mit Metadaten und Spatial Indizes
├── 03_maerchendaten.sql   -- Wald, See, Lichtung, Orte, Wege und rund 100 000 Bäume
├── 04_laender.sql         -- Ländergrenzen für die Weltkarten (Natural Earth 1:110 Mio., gemeinfrei)
├── 05_ords.sql            -- ORDS-Modul „folien“ mit allen Endpunkten der Folien
└── 06_pruefung.sql        -- prüft die Märchendaten; jede Zeile muss „ja“ zeigen
```

## Voraussetzungen

1. **Oracle AI Database 26ai**, zum Beispiel die kostenlose Ausgabe Oracle AI Database 26ai Free. Oracle Spatial ist
   in allen Editionen ohne Zusatzlizenz enthalten.
2. **ORDS** (Oracle REST Data Services), an diese Datenbank angebunden. Die Folien erwarten ORDS unter
   `http://localhost:8080/ords/`; eine andere Adresse lässt sich einstellen (siehe „Folien zeigen“).
3. **SQLcl, SQL\*Plus oder SQL Developer** zum Ausführen der Skripte. Die Skripte beenden PL/SQL-Blöcke mit `/`, und
   `01_benutzer.sql` fragt das Kennwort über eine Ersetzungsvariable ab.
4. **Python 3** für den lokalen Webserver.
5. Ein aktueller Browser.

## Datenbank einrichten

Alle Skripte laufen in der Pluggable Database, in der die Demo liegen soll. Bei Oracle AI Database 26ai Free heißt sie
standardmäßig `FREEPDB1`. Der Benutzer DOAG_SPATIAL legt seine Daten im Tablespace `USERS` ab; heißt er in der eigenen
Datenbank anders, ist das in `01_benutzer.sql` anzupassen.

Ausführen im Ordner `Datenbank`, der Reihe nach:

1. Als Benutzer mit DBA-Rechten, etwa SYS:
   1. `00_zuruecksetzen.sql` – beendet offene Sitzungen von DOAG_SPATIAL und löscht den Benutzer, falls es ihn gibt.
      Nur in einer Demo-Datenbank ausführen.
   2. `01_benutzer.sql` – legt DOAG_SPATIAL an und fragt dessen Kennwort ab.
2. Als DOAG_SPATIAL:
   1. `pa_geo.pck`
   2. `02_tabellen.sql`
   3. `03_maerchendaten.sql` – dauert einige Minuten, fast nur wegen der Bäume
   4. `04_laender.sql` – dauert bis zu zwei Minuten
   5. `05_ords.sql` – meldet das Schema bei ORDS an und legt das Modul „folien“ an
   6. `06_pruefung.sql` – in jeder Zeile muss die Spalte `ok` „ja“ zeigen

Beispiel mit SQLcl; `<pdb>` ist der Name der Pluggable Database, Rechner und Port sind an die eigene Installation anzupassen:

```
cd Datenbank
sql sys@//localhost:1521/<pdb> as sysdba
@00_zuruecksetzen.sql
@01_benutzer.sql
connect doag_spatial@//localhost:1521/<pdb>
@pa_geo.pck
@02_tabellen.sql
@03_maerchendaten.sql
@04_laender.sql
@05_ords.sql
@06_pruefung.sql
```

Danach liefert `http://localhost:8080/ords/doag_spatial/folien/elternhaus` im Browser eine kurze JSON-Antwort. Kommt
stattdessen eine Fehlerseite, ist ORDS nicht an diese Pluggable Database angebunden oder `05_ords.sql` fehlt.

Für einen Neuanfang die ganze Reihe von vorn ausführen: `00_zuruecksetzen.sql` löscht dabei alles Bisherige.

## Folien zeigen

Die Folien müssen über einen Webserver geöffnet werden. Als Datei geöffnet (Doppelklick auf `Folien.html`) schickt
der Browser keine Herkunft mit, und ORDS lehnt die Abrufe ab.

1. **Windows:** `Vortrag\start.cmd` starten. Es startet den Webserver in einem minimierten Fenster und öffnet
   `http://localhost:8765/Folien.html`. Schließt man das Fenster, ist der Webserver beendet.
2. **macOS und Linux:** im Hauptordner des Repositorys

   ```
   python3 -m http.server 8765 --bind 127.0.0.1 --directory Vortrag
   ```

   ausführen und `http://localhost:8765/Folien.html` im Browser öffnen.

Läuft ORDS unter einer anderen Adresse als `http://localhost:8080/ords/`, ist in `Vortrag/Folien.html` die Zeile
`const ORDS_BASE = 'http://localhost:8080/ords/doag_spatial/folien/';` anzupassen. Findet eine Folie die Datenbank
nicht, zeigt sie „Keine Verbindung zur Datenbank“.

Die Folien sind für ein Browserfenster von 1920 × 1080 Pixeln gestaltet. Ist das Fenster kleiner oder steht die
Bildschirmskalierung über 100 %, laufen Texte über; dann hilft es, die Ansicht im Browser zu verkleinern, etwa auf
67 %.

Tasten:

1. Pfeiltasten oder Leertaste: blättern
2. `F`: Vollbild
3. `Enter`: Uhr starten und einblenden (zu Beginn des Vortrags)
4. `T`: Soll- und Ist-Zeit ein- oder ausblenden
5. `R`: Uhr zurück auf 0:00
6. `E`: Erzähler der Kapitelfolie noch einmal abspielen
7. `Z`: Zaubersprüche hell oder dunkel (der Browser merkt sich die Wahl)

Auf den Kapitelfolien liest eine Erzählerstimme den Märchentext vor. Der Browser spielt Ton erst ab, nachdem man
einmal in die Seite geklickt hat.

## Folien ohne Installation

`Vortrag/Folien.pdf` enthält alle Folien mit den Ergebnissen eines Laufs auf der Demo-Datenbank. Es braucht weder
Datenbank noch Webserver.

## Quellen

1. **Ländergrenzen:** Natural Earth, 1:110 Mio., gemeinfrei (naturalearthdata.com)
2. **Szenenbilder:** eigene Illustrationen von Karin Patenge
3. **Erzählerstimme:** erzeugt mit der Sprachsynthese Piper und der Stimme „Thorsten“ (`de_DE-thorsten-high`, CC0)
