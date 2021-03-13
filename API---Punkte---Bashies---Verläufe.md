Diese API ist für die ingame Anzeige von Verläufen gedacht und darf, weil sie rechenintensiv ist auch nur dafür verwendet werden.

Die Bilder sind unter https://ds-ultimate.de/api/picture/{server}-{world}-{type}-{id}-{diagramtype}.{ext} verfügbar

Der Text in geschwungen klammern steht für Einstellungsmöglichkeiten diese sind:
* **server**: Sprachkürzel des Servers (z.B. de für https://www.die-staemme.de)
* **world**: Spielwelt des Servers (z.B. 175 für Welt 175). Bei Sonderwelten (Causal / Speed / ...) gehört der Buchstabe ebenfalls hier dazu (z.B. p12 für Causal 12)
* **type**: Wovon soll ein Diagramm erzeugt werden? (a für Stämme, p für Spieler, v für Dörfer)
* **id**: Die id des Stammes / Spielers / Dorfes
* **diagramtype**: Was für ein Diagramm soll erzeugt werden?
  * **points**: Punkteverlauf (Stamm / Spieler / Dorf)
  * **rank**: Rangverlauf (Stamm / Spieler)
  * **gesBash**: Bashpunkteverlauf (Gesamt) (Stamm / Spieler)
  * **offBash**: Bashpunkteverlauf (Offensiv) (Stamm / Spieler)
  * **deffBash**: Bashpunkteverlauf (Defensiv) (Stamm / Spieler)
  * **utBash**: Bashpunkteverlauf (Unterstützer) (Stamm / Spieler)
* **ext**: Dateiformat welches die Ausgabe haben soll. Derzeit sind folgende möglich:
  * **png**: PNG-Grafik (verlustlose kompression)
  * **jpg** / **jpeg**: JPEG-Grafik (verlustbehaftete kompression, dafür etwas kleiner)
  * **base64**: PNG-Grafik, welche zur Verwendung in src tags bei HTML optimiert wurde (siehe [Wikipedia](https://en.wikipedia.org/wiki/Data_URI_scheme))

Die damit erstellten Bilder haben Standardmäßig die Abmessungen 350x140 (WxH) sind andere Abmessungen notwendig so ist dies über eine der Erweiterten URLs möglich:  
https://ds-ultimate.de/api/picture/{server}-{world}-{type}-{id}-{diagramtype}-w-{width}.{ext}  
https://ds-ultimate.de/api/picture/{server}-{world}-{type}-{id}-{diagramtype}-h-{height}.{ext}  
https://ds-ultimate.de/api/picture/{server}-{world}-{type}-{allyID}-{diagramtype}-{width}-{height}.{ext}  

Wenn nur die Breite oder die Höhe angegeben ist (die ersten beiden URLs), so wird die andere Abmessung über das Seitenverhältnis von 35/14 berechnet.  
Die Höhe und Breite kann maximal 5000 Pixel betragen (willkürliche Wahl um den Server zu schonen, weil so große Bilder viel Memory beim generieren brauchen).  
Es wird empfohlen, dass die Breite mindestens das Doppelte der Höhe ist (damit die Graphen noch halbwegs schön aussehen)