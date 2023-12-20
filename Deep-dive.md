# Hardware
the project makes use of:
- [Adafruit Feather M0](https://www.adafruit.com/product/3010) (ATSAM21 + ATWINC1500) uController
- Adafruit OLED FeatherWing 128x32 128x32 display shield
- BME280 I2C/SPI Sensor Breakout Board
- MCP9808 I2C/SPI Sensor Breakout Board
- AS7262 I2C/SPI Sensor Breakout Board

# Software
The weather station is able to read data from available sensors using the I2C bus. Information on temperature, luminance and pressure is acquired. Software application uses predefined latitude and longitude coordinates to request the weather data. The current version of the project covers the coordinates of the following cities:
* Warsaw
* Cracow
* Gdansk

In addition, project uses the [ip-api.com](ip-api.com) to get the user's current location based on the WIFI IP. That information allows MCU to get the latitude and longitude of the user and pings the OpenWeatherMap API.


## Project File structure:
Project was build with the usage of PlatformIO framework. It is available as Visual Studio Code extension or CLI tool. Main file invokes initialization functions and contains main state machine for the user interface handling. It is possible to use serial port for output messages - in Common.h file there are directives to enable status and requests printing. 
`ApiConfigExample.h and WifiConfigExample.h are just files templates!`

```
|
|-- src
|   |
|   |- Main.h (main of the program)
|   |- Main.cpp
|   |- ApiConfig.h  (configuration for api calls, it should be created based on the example file)
|   |- ApiConfig.cpp
|   |- WebClient.h  (webclient for api calls)
|   |- WebClient.cpp
|   |- WifiConfig.h (configuration for wifi connection, it should be created based on the example file)
|   |- WifiConfig.cpp
|   |- Display.h    (working with oled display)
|   |- Display.cpp
|   |- JsonParser.h (parsing the reponse from API)
|   |- JsonParser.cpp
|   |- Common.h     (debug switches)
|
|- LICENSE
|- platformio.ini
|- README.md --> This file
```