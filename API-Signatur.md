Diese API ist für die Signaturen im Forum.

Die Bilder sind unter https://ds-ultimate/api/{server}/{world}/signature/{type}/{id} verfügbar

Der Text in geschwungen klammern steht für Einstellungsmöglichkeiten diese sind:
* **server**: Sprachkürzel des Servers (z.B. de für https://www.die-staemme.de)
* **world**: Spielwelt des Servers (z.B. 175 für Welt 175). Bei Sonderwelten (Causal / Speed / ...) muss der interne name des Servers angegeben werden (NICHT der Name von DS) z.B. Die Speed runde 3048 heißt intern s3048 / Die HighPerformance Runde 13 heißt hp13. Diese namen können in den URLs der entsprechenden Welt gefunden werden /{server}/{weltname}/...
* **type**: Bisher wird nur der Typ **player** unterstützt
  * **player**: die aktuellen Werte und ein Punkteverlauf (der letzten 15 Tage) (Spieler)
  * **playerTop**: Die bestwerte (Spieler)
* **id**: Die id des Spielers

Sollte ein Spieler nicht mehr auf der Welt existieren, so wird automatisch die entsprechende Bestwert-Signatur verwendet

Die Grösse der Signatur beträgt 500x60, diese kann nicht angepasst werden.