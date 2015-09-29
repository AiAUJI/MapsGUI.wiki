### API

## Adding objects to the map
In order to make the API work, you have to send a message to the Agent with the following contents, there is a fully working demo in [DemoSenderBehaviour](https://github.com/AiAUJI/MapsGUI/blob/master/src/agent/DemoSenderBehaviour.java).

| Content   |      Object      |  Response | Description |
|:----------|:-------------:|:------:|:--------|
| drawMarker |  Marker | OK/NOT OK: reason | Draws a given marker in the map. |
| updateMarker |    Marker   |   OK/NOT OK: reason | Updates a marker. |
| deleteMarker | Marker |    OK/NOT OK: reason | Deletes a given marker from the map. |
| drawRoute | Route |    OK/NOT OK: reason | Draws a given route in the map. |
| deleteRoute | Route |   OK/NOT OK: reason | Deletes a given route from the map.|
| drawPolyline | Polyline |   OK/NOT OK: reason | Draws a given polyline in the map. |
| deleteMarkers | -- |    OK/NOT OK: reason | Deletes all markers from the map. |
| deleteRoutes | -- |    OK/NOT OK: reason | Deletes all routes from the map. |
| deleteAll | -- |    OK/NOT OK: reason | Clears the map. |
| addStringToLog1 | String (setContent) |    OK/NOT OK: reason | Adds the string to the upper logs panel. |
| addStringToLog2 | String (setContent) |    OK/NOT OK: reason | Adds the string to the lower logs panel. |
| updateChartOne | Graph |    OK/NOT OK: reason | Updates left chart with the given data. |
| updateChartTwo | Graph |    OK/NOT OK: reason | Updates right chart with the given data. |


All objects can be found in [model](https://github.com/AiAUJI/MapsGUI/tree/master/src/model).

## Getting callback information from the map

The Response API will send a message to any interested party when a marker has been clicked and when a marker has been deleted. In order to get the messages the agent should register himself with type "Listener". A working demo can be found in [DemoListenerBehaviour](https://github.com/AiAUJI/MapsGUI/blob/master/src/agent/DemoListenerBehaviour.java)

| Response | Description |
|:----------|:--------|
| Clicked ID | The marker with id ID has been clicked and its information is being displayed. |
| Deleted ID | The marker with id ID has been deleted from the map. |