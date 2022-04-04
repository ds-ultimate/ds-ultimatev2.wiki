Alle hier gelisteten APIs sind für externe Tools gedacht. Um sie benutzen zu können wird ein API-Key benötigt, dafür bitte bei den Admins nachfragen.

**!Wichtig!** Alle API Endpoints müssem mit dem header `Accept: application/json` abgefragt werden. Ansonsten wird nichtsagender HTML Code zurück gegeben

# Angriffsplaner
## Erstellen
Auf den endpoint `/toolAPI/attackPlanner/create` muss eine POST Request geschickt werden. Die notwendigen Paramter sind:
* **world**: der name der Welt (z.B. 189, 200, p10). Für sonderwelten muss der name wie er bei uns benutzt wird verwendet werden
* **server**: der name des Servers (z.B. de, ch)
* **sitterMode**: ob die Links für eine UV generiert werden sollen (true falls ja, alles andere ist nein)
* **API_KEY**: zur Authentifikation
* **items**: Hier muss ein Array von Werten übergeben werden (z.B. mit HTML namen items[0][source]). Das sind die Angriffe die gespeichert werden sollen
  * **source**: Ausgangsdorf (Dorf-ID)
  * **destination**: Zieldorf (Dorf-ID)
  * **slowest_unit**: Einheiten ID (so wie in Workbench)
  * **arrival_time**: unix timestamp in Sekunden mit Ankunftszeit
  * **type**: ID des Typs (so wie in Workbench)


Als Rückgabewert bekommt man ein JSON file mit:
* **id**: Die interne ID des erstellten Angriffsplanes
* **edit**: Der Bearbeitungslink
* **show**: Der Ansehenlink

