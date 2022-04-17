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
  * **support_boost**: Gleitkomma Wert des Unterstützungs boosts - 0 / 0.1 / 0.2 / 0.3 -> andere Werte Produzieren fehler beim bearbeiten, werden allerdings aktuell nicht abgefangen
  * **tribe_skill**: Gleitkomma Wert des Stammes boosts - 0 bis 0.2 in 0.01 schritten -> andere Werte Produzieren fehler beim bearbeiten, werden allerdings aktuell nicht abgefangen
  * **ms**: Millisekunden des Angriffes


Als Rückgabewert bekommt man ein JSON file mit:
* **id**: Die interne ID des erstellten Angriffsplanes
* **edit**: Der Bearbeitungslink
* **show**: Der Ansehenlink
* **edit_key**: Der Bearbeitungs-key
* **show_key**: Der Ansehen-key

## Angriffe Hinzufügen
Auf den endpoint `/toolAPI/attackPlanner/createItems` muss eine POST Request geschickt werden. Die notwendigen Paramter sind:
* **id**: Die ID des Angriffsplanes
* **edit_key**: der Bearbeitungs-key dieses Planes
* **API_KEY**: zur Authentifikation
* **items**: Siehe erstellen

Als Rückgabewert bekommt man ein JSON File. Aussehen genauso wie bei erstellen

## Alle Angriffe löschen
Auf den endpoint `/toolAPI/attackPlanner/clear` muss eine POST Request geschickt werden. Die notwendigen Paramter sind:
* **id**: Die ID des Angriffsplanes
* **edit_key**: der Bearbeitungs-key dieses Planes
* **API_KEY**: zur Authentifikation

Als Rückgabewert bekommt man ein JSON file mit:
* **id**: Die ID des Angriffsplanes
* **success**: Hier wird aktuell immer true zurück gegeben


## Abgelaufene Angriffe löschen
Auf den endpoint `/toolAPI/attackPlanner/destroyOutdated` muss eine POST Request geschickt werden. Die notwendigen Paramter sind:
* **id**: Die ID des Angriffsplanes
* **edit_key**: der Bearbeitungs-key dieses Planes
* **API_KEY**: zur Authentifikation

Als Rückgabewert bekommt man ein JSON file mit:
* **id**: Die ID des Angriffsplanes
* **success**: Hier wird aktuell immer true zurück gegeben