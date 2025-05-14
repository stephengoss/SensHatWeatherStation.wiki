Welcome to the SensHatWeatherStation wiki!

This is a python script for a raspberry pi connected to a sens hat to work as a weather station.

Based on code originally created by John M. Wargo https://johnwargo.github.io/

It supports the temperature sensor in the sens hat (not accurate as it is too close to the cpu).
a DS18B20 external sensor, this it will detect and use if present.

Displays the values on the LED display.

Sends the values to the IBM underground weather server.

Displays a graphic of a tick to indicate that the upload was successful and a cross if not.

If the temperature is dropping a blue down arrow is shown if the temperature is rising it shows a red up arrow.
If the temperature is stable a green bar is displayed.

The brightness of the display is brighter in day than in night (saves power and reduces environmental light pollution).