### API

In order to make the API work, you have to send a message to the Agent with the following contents, there is a fully working demo in [SenderBehaviour](https://github.com/AiAUJI/MapsGUI/blob/master/src/agent/SenderBehaviour.java).

| Ontology   |      Object      |  Response ontology | Description |
|:----------|:-------------:|:------:|:--------|
| drawMarker |  Marker | OK/NOT OK: reason | Draws a given marker in the map. |
| updateMarker |    Marker   |   OK/NOT OK: reason | NOT IMPLEMENTED |
| deleteMarker | Marker |    OK/NOT OK: reason | Deletes a given marker from the map. |
| drawRoute | Route |    OK/NOT OK: reason | Draws a given route in the map. |
| deleteRoute | Route |   OK/NOT OK: reason | Deletes a given route from the map.|
| drawPolyline | Polyline |   OK/NOT OK: reason | Draws a given polyline in the Map |
| deleteMarkers | -- |    OK/NOT OK: reason | Deletes all markers from the map. |
| deleteRoutes | -- |    OK/NOT OK: reason | Deletes all routes from the map. |
| deleteAll | -- |    OK/NOT OK: reason | Clears the map. |

All objects can be found in [model](https://github.com/AiAUJI/MapsGUI/tree/master/src/model).