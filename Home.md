# Project-CNC-1 Wiki 
<a id="start"></a>

[Ablauf Einweisung](#ablauf-einweisung)

[Einarbeitung CAM Software](#einarbeitung-cam-software)

[Vorbereitung](#vorbereitung)

[Einschalten](#einschalten)

[Einrichten](#einrichten)

[Fräsen](#fraesen)

[Ausschalten](#ausschalten)

[Nachbereitung](#nachbereitung)


<hr>


## <span style="color:aqua">Ablauf Einweisung</span> <a id="ablauf-einweisung"></a>
#### 1) Einweisung erfolgt NUR mit konkretem Projekt (Allgemeine Einweisungen sind erfahrungsgemäß nicht sinnvoll)

#### 2) Abfrage Projektdetails & Entscheidung, ob das Projekt sinnvoll an der CNC umsetzbar ist

- mit anderen Maschinen / Werkzeugen einfacher umsetzbar ?
- max. Abmessungen
- Geometriebesonderheiten (Rundungen, Hinterschnitte, ...)
- Zeitfaktor
- Material (möglichst keine Werkstoffe, die bei der Bearbeitung gekühlt werden müssen)
- ...

#### 3) Abfrage der Erfahrung bzgl. CAM Programmierung und CNC gesteuerten Maschinen

- KEINE Grundlagen CAM Programmierung vorhanden
    - Auf verschiedene CAM Tutorials verweisen (dazu gibt es mittlerweile ausreichend Material im Internet - siehe Wiki)
    - Um Eigeninitiative bitten, um sich in die Grundlagen einzuarbeiten
- Grundlagen CAM Programmierung vorhanden
    - Im optimalen Fall wurde bereits was im CAM Programm der Wahl vorbereitet
    - Gemeinsam die Projektdetails anhand des CAM Programms besprechen

#### 4) CAM Projekt gemeinsam kontrollieren, überarbeiten und simulieren

- Bearbeitungsnullpunkt
- Bearbeitungsreihenfolge - Bearbeitung von innen nach außen (Konturen i.d.R. zuletzt)
- Werkzeugwahl
    - Fräserauswahl (siehe Sorotecdokumente)
    - Drehzahlen und Vorschubberechnung (hier eher konservativ vorgehen)
    - ...
- Simulieren und prüfen auf mögliche Kollisionsgefahren
- Korrekten Postprozessor einrichten und GCode erzeugen/überprüfen/ simulieren

#### 5) Persönliche Schutzausrüstung (Brille, Ohrenschutz, ...)

#### 6) Maschineneckdaten und -funktion erklären (teilweise schon beim CAM Programmieren)

- max. Abmessungen (Platz für Spannmöglichkeiten beachten)
- Maschinennullpunkt erklären
- Einschaltprozess
    - PC
    - Steuerung
    - ...
- Erklären der Achsen und Verfahrrichtungen samt Handrad
- Kühlung checken (Kühlmittelstand, ...)
- Warmlaufphase
- Einrichtung Rohteil
    - Opferplatten !
    - Aufspannung Rohteil
    - Spannmittelarten und -position (penibel mögliche Kollision vermeiden)
    - ...
- Werkzeug-/ Fräserwechsel
- Einrichtung Bearbeitungsnullpunkt auf/an Rohteil
- Programm einlesen
- Absaugung
- Bearbeitungsstart & Abbruch erklären (Notaus, ...)
- Programm- und/oder Werkzeugwechsel (falls nötig)

#### 7) Nachbereitung

- Abspannen
- Aufräumen
- Ausschalten
- ...

#### 8) Freischaltung erst nachdem zweites Projekt durchgeführt und das selbstständige Arbeiten nachgewiesen wurde

[Nach oben](#start)


<hr>


## <span style="color:aqua">Einarbeitung CAM Software</span> <a id="einarbeitung-cam-software"></a>

### Estlcam

- Hilfreiche Kurzerklärungen von Christian Knüll, dem Erfinder von Estlcam
    
    - [ESTLCam Craskurs](https://www.youtube.com/watch?v=od0ZFGGbvX8)
    - [Manuelle Konturenerkennung](https://www.youtube.com/watch?v=1x3rO7cl8eM)
    - [Die Hilfefunktionen](https://www.youtube.com/watch?v=3ujPAEB8xeg)
    - [Punktsammelfunktionen / Automatik / Schnittpunkte und Kreismittelpunkte...](https://www.youtube.com/watch?v=O0xtEga1tz8)
    - [Auswählen, Gruppieren und Sperren](https://www.youtube.com/watch?v=wan1u1ivtWE)
    - [Werkzeugliste, Listenanscht](https://www.youtube.com/watch?v=hAuFUJFVQ4M)

### Fusion360

- Links
    - [Fusion360 Tutorials with Lars Christensen](https://www.youtube.com/@cadcamstuff)
    - [Fusion360 für Holzbastler](https://www.youtube.com/@fusionfurholzbastler1901/featured)
    - [Fusion360 für Holzbastler - Playlist](https://www.youtube.com/@fusionfurholzbastler1901/playlists)
    - [know-how-schmiede](https://www.youtube.com/@knowhowschmiede/featured)
    - [Harald Hartmann](https://www.youtube.com/@HaraldHartmann/videos)
    - viele weitere Tutorials unter Google Suche [Fusion360 Tutorials](https://www.google.com/search?q=fusion360+tutorials&rlz=1C5CHFA_enDE697DE697&oq=fusion360+tutorials&aqs=chrome..69i57j0i10i512l2j0i10i15i22i30j0i22i30l5.6894j0j7&sourceid=chrome&ie=UTF-8)


### Weiterführende Dokumentation
    
- [Auswahltabelle Schaftfräser](https://webseite.sorotec.de/download/fraesparameter/fraeser_verwendung_schaftfraeser.png)
- [Schnittwerte Schaftfräser](https://webseite.sorotec.de/download/fraesparameter/schnittwerte.pdf)
- [Fräsparameter Planfräser - Berechnungen und Praxistipps](https://webseite.sorotec.de/download/fraesparameter/schnittwerte_planfraeser.pdf)

[Nach oben](#start)


<hr>


## <span style="color:aqua">Vorbereitung</span> <a id="vorbereitung"></a>
Im ToolsLocker Fach "CNC-Zubehör" (Freischaltung erforderlich) befindet sich ein Zubehörbehälter für die CNC-1, bestehend aus: 
* ==> Auflistung einfügen

Bitte immer sicherstellen, dass nach der Arbeit alles - komplett - zurückgestellt wird.

(Bild?)
- Estlcam Nutzung: Estlcam LPT / Parallelport Adapter an Control Box aufstecken und via USB-Kabel mit dem PC verbinden
<img width="300" alt="Estlcam Adapter" src="https://github.com/makerspace-wi/Project-CNC-1/assets/42463588/a097dce2-ab0c-491a-bc1a-db946ccfc959">

- Kühlwasserstand prüfen, sollte über der Markierung sein - evtl. destilliertes Wasser nachfüllen! Vorratsbehälter und handlicher Meßbecher stehen unten rechts von der Fräse vor der Absauge. Bei normalem Kühlwasserfluß blinkt - oben neben dem Kühlwasserbehälter - eine rote Leuchtdiode ca. 2 x pro Sekunde.
- Opferplatte als Unterlage bereit halten. Die Opferplatte soll verhindern, dass in die Spann-/Grundfläche gefräst wird, wohl aber das Werkstück 'durchgefräst' wird. <br> Geeignetes Material sind z.B. MDF-Platten
- Fernsteuerung bereit legen und darauf achten, dass diese auch am LPT / Parallelport Adapter eingesteckt ist
- Werkzeughöhensensor bereit legen - liegt im Tools Locker bei den CNC-Werkzeugen in Karton 'CNC-1'
- 2 Schraubenschlüssel zum öffnen der Überwurfmutter hängen links an der Wand
- Stufenspannpratzenset liegt links in einem der Sortimentskastenschublade. Achtung! Entweder die kurzen Gewindestangen nehmen oder die langen weit genug eindrehen, um Berührung mit der Spindel zu vermeiden. 
- Staubsauger und evtl. Pinsel
- Überwurfmutter
- Spannzangenset verschiedenster Durchmesser liegen auf der vorderen Ablage der Fräse
- geeignenten Fräser bereit halten

[Nach oben](#start)


<hr>


## <span style="color:aqua">Einschalten</span> <a id="einschalten"></a>

Als Hauptschalter wurde rechts an der Fräse eine schaltbare Steckdosenleiste angebracht. Über diesen Schalter wird die gesamte Fräse und auch der PC bestromt.

<img src="https://github.com/makerspace-wi/Project-CNC-1/assets/42463588/2d58f718-0eec-4a58-a065-c1e665cabbe9" width="500px"><br>
<br>
Nach dem Einschalten der Steckdosenleiste muss noch der PC an seinem Einschaltknopf aktiviert werden.
<br> <br>
Ca. 10 Sekunden nach dem Einschalten der Steckdosenleiste sollte im Display eine Flussmenge >500ml/min angezeigt werden.<br>Ist dies erfüllt, kann mit dem RFID-Chip eingeloggt werden<br>
Gelegentlich kann es sein, dass das Lesegerät den Chip nicht erkennt, dann - und nur dann - den kleinen roten RESET-Button drücken und abwarten, bis sich die CNC-1 mit unserem Zugangssystem synchronisiert hat. Danach sollte der Chip ohne Probleme erkannt werden.
<br>
<img src="https://github.com/makerspace-wi/Project-CNC-1/assets/42463588/add874ef-636c-4f68-85cb-b5dd752acd9a" width="500px"><br>
<br>
#### Estlcams CNC Controller V11 starten <br>
Zwischenzeitlich sollte der PC hochgefahren sein und den 'Desktop' zeigen.<br>
<br>
<img src="https://github.com/makerspace-wi/Project-CNC-1/assets/42463588/a93acbed-456d-4f20-8c42-e8e663094b89" width="500px"><br><br>
Das Programm &nbsp;<i>CNC Controller V11</i> &nbsp; mit Doppelklick starten - du erhältst folgenden Startbildschirm:<br>
<br>
<img src="https://user-images.githubusercontent.com/42463588/128328089-174bd2f8-ad21-4cdb-ae79-928e339b2ae2.jpg" width="500px" border = "0" alt="Box_11"><br>

Die X-, Y- und Z-Position des Fräsmotors kann per Fernsteuerung, per Befehl in der Kommandozeile, als auch per Mausklick auf die blauen Richtungspfeile gesteuert werden.<br>
Jedes Feld und jede Funktion wird ausführlich erklärt, wenn man den Mauszeiger darüber positioniert.<br>

<img src="https://user-images.githubusercontent.com/42470750/203062942-5aad268b-3a6c-4efd-95e9-3add23fc373e.jpg" width="500" border = "0" alt="Box_16"><br>

Sollten die roten Kreise am unteren rechten Rand des Fensters erscheinen, wurde das einloggen vergessen (die Steuerung ist aus!!!).<br><br>

## ! Bitte unbedingt beachten !
## Die Frässpindel muss immer zu Beginn ohne Last ca. 10 Minuten bei 6000 U/min warm laufen!

[Nach oben](#start)


<hr>


## <span style="color:aqua">Einrichten</span> <a id="einrichten"></a>
### Funktionen Fernsteuerung
Der <b>Joystick</b> der Fernsteuerung hat folgende Funktionen:
- hoch/runter: Bewegung der Y-Achse nach hinten/vorne - je größer die Auslenkung, desto schneller die Achsenbewegung.
- links/rechts: Bewegung der X-Achse nach links/rechts - je größer die Auslenkung, desto schneller die Achsenbewegung.
- Drehung des Joysticks nach rechts/links: Bewegung der Z-Achse nach open/unten - je weiter die Drehung, desto schneller die Achsenbewegung.

Der <b>Drehgeber</b> bewegt immer die Achse, die zuletzt mit dem Joystick verfahren wurde - also automatisch die richtige.
Leuchtender <b>Taster</b> (blau) in der Mitte: <b>Abnullen</b> -> kurz drücken nullt die ausgewählte Achse, lang drücken nullt alle ab.

### Programmablauf steuern
- Ein Druck auf den mit "S" beschrifteten Knopf startet oder Stopt die Spindel manuell 
- Ein Druck auf den mit "F" beschrifteten Knopf startet das geladene CNC Programm
- Durch drehen am "F" Knopf kann die Vorschubgeschwindigkeit von 0 bis 100% angepasst werden
- Durch drehen am "S" Knopf kann die Spindeldrehzahl von 0 bis 200% variiert werden
- Drücken bei laufendem Programm einen der beiden Knöpfe pausiert das Programm
<br><br>
<img src="https://github.com/makerspace-wi/Project-CNC-1/assets/42463588/439e3270-6f23-4c2f-b172-b60a9c399b61.jpg" width="500" border = "0" alt="Fernsteuerung"><br><br>

### Fräser montieren
Jeder Nutzer der Fräse sollte sich einen eignen Satz (Holz) Fräser anschaffen, vielleicht auch mit jemandem teilen.<br>
Wir empfehlen einen Satz zweischneidiger Flach-Schaftfräser mit den Durchmessern 3mm, 4mm, 6mm und 8mm - ggf. in 2 Schnittlängen. Vielleicht auch einen Gravierfräser<br>
Bezugsquelle(n):<br>https://www.sorotec.de/shop/Zerspanungswerkzeuge/sorotec-werkzeuge/2-schneider/Schaftfraeser-HOLZ/
  
Fräserauswahl:<br>https://www.sorotec.de/webshop/Datenblaetter/fraeser/fraeser_verwendung_schaftfraeser.png<br><br>
Fräsmotor mittels Fernsteuerung, Maus oder Direkteingabe an eine geeignete Position fahren<br> 
  
### __HILFE! - Ich habe eine Achse in den Endstop gefahren__ :scream:<br>
Wenn dies passiert ist - bitte einfach die Ruhe bewahren! Die Software hat sofort alle Bewegungen gesperrt und am unteren Rand des Bildschirms wird auch darauf hingewiesen (in roter Schrift & blinkend). In diesem Fall die 'F11' Taste gedrückt halten und die betroffene Achse manuell aus dem Endstopp fahren - danach ist die Welt wieder in Ordnung.<br><br>

- passende Spannzange und Überwurfmutter aus dem Sortiment entnehmen und in den Spindelmotor einsetzen (leicht andrehen) 
- Fräser tief genug einsetzen und dann mit den beiden Schraubenschlüssel die Überwurfmutter spannen
### Spannzangen
==> Hier Bild unserer verfügbaren Spannzangen<br>
Bestand im August 2023:<br>Spannzangenset für folgende Schaftdurchmesser: ==> Spannzangen auflisten und 1 Überwurfmuttern<br>

### Werkstück einspannen
Werkstück und Opferplatte werden mit dem verfügbaren Stufenspannpratzenset (liegt rechts in einem der Sortimentskastenschublade) sicher auf der Arbeitsfläche fixiert.<br>Achtung! Entweder die kurzen Gewindestangen nehmen oder die langen weit genug eindrehen, um Berührung mit der Spindel/Fräser zu vermeiden. 
### Bearbeitungsnullpunkt festlegen
####  Z-Koordinate - Werkzeuglänge automatisch antasten
images/antasten-1.jpeg
<img width="400" alt="Antasten" src="/images/antasten-1.jpeg"><br>
<img width="400" alt="Antasten" src="https://github.com/makerspace-wi/Project-CNC-1/assets/42463588/7af5458e-dced-41ec-a34c-92eb16ef2a7a.jpg"><br>
Den beweglichen Abstandssensor (kleine Kupferplatte) mit der roten Buchse verbinden. Immer zuerst prüfen, ob die Auslösung funktioniert, indem die Kuperplatte kurz an den Fräser gehalten wird. Die Auslösung wird auf dem Bildschirm angezeigt und kann mit F11 wieder gelöscht werden.<br>Den Sensor auf dem Werkstück platzieren, festhalten und den Fräser kurz darüber positionieren.
Dann über den ESTLCAM Bildschirm den Werkzeuglängenmessbutton anklicken und warten, bis die automatische Messung abgeschlossen ist.<br>

![image](https://github.com/makerspace-wi/Project-CNC-1/assets/42463588/d34fb7c4-3960-4acf-b6da-11af7f4a7111)<br>
Danach Tastplatte mit Kabel entfernen.

####  Z-Koordinate - Werkzeuglänge manuell antasten
??? Bild manuelles Antasten ???????

Den Fräser wenige Millimeter über das Werkstück fahren und ein dünnes Blatt Papier unter dem Fräser auf die Werkstückoberfläche legen. Danach den Fräser Richtung mit <b>geringem Vorschub</b> Richtung Blatt Papier/ Werkstückoberfläche fahren und dabei das Blatt Papier solang leicht hin und her bewegen bis es sich nicht mehr bewegen lässt. Fräser in dieser Position belassen und in der Steuerung die Z-Koordinate auf 0 setzen.

#### X- und Y-Koordinaten
??? Bild Fräser an Werkstückkante ???

Den Fräser an die vordere linke Ecke (sollte im CAM-Fräsprogramm entsprechend als Berarbeitungsnullpunkte definiert worden sein!) fahren und in der Steuerung die X- und Y- Koordinate auf 0 setzen.


[Nach oben](#start)

<hr>

## <span style="color:aqua">Fräsen</span> <a id="fraesen"></a>



Im folgenden wird davon ausgegangen, dass
- das Werkstück als 3D Modell z.b. in Fusion360 oder mit einem 2D-Programm (z.B. LibreCAD oder Inkscape) erstellt und gespeichert wurde - z.B. Werkstück.dxf
- das .dxf File (z.B. Werkstück.dxf) in Estlcam geöffnet, die Werkzeugliste und Fräsbahneigenschaften bearbeitet sind 
- die Estlcam Projektfile z.B. als Werkstück.nc auf USB-Stick oder Rechner gespeichert wurde 
### .nc Projekt File von USB-Stick oder lokalem Speicher laden
<br><br>
<img width="600" src="https://github.com/makerspace-wi/Project-CNC-1/assets/42463588/f38c48c7-d713-4abf-894e-8fc9261ca2e4">

[Nach oben](#start)


<hr>


## <span style="color:aqua">Ausschalten</span> <a id="ausschalten"></a>

tbd

[Nach oben](#start)


<hr>


## <span style="color:aqua">Nachbereitung</span> <a id="nachbereitung"></a>

tbd

[Nach oben](#start)
