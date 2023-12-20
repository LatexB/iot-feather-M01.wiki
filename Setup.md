## Quick Startup

To use MCU as the weather station it is necessary to edit the code. Project was build with the usage of PlatformIO framework. It is available as Visual Studio Code extension or CLI tool. In the project structure there is a two config files that require edit:
1. WifiConfigExample.h
1. ApiConfigExample.h

To properly build the project, user need to copy these files and delete the *Example* word from their names. After the renaming operation, in the first file, the user must enter WIFI credentials - SSID and password. In the next step, user should create account on the [OpenWeatherMap site](https://openweathermap.org) and request the API key - activation of the API key usually takes several hours. In the second file user should enter available key as API define directive. 

_After these steps user could upload the code with the use of platformIO extension._

`!Warning!
Project work only with the available wifi connection.
`


In order to realize the full potential of the design supplied with additional sensors, user need to make the necessary connections. All of the sensors need to be connected to same potential and communication bus. Project utilizes the I²C protocol to communicate with the sensors, for this reason, the sensors should be connected to the SCL and SDA leads. 

Adafruit Feather M0 WiFi - ATSAMD21 pinout
<p align="center">
<figure>
  <img
  src="https://github.com/LatexB/iot-feather-M01/assets/95683261/c466ea32-2862-4edf-9a06-37ab6cecd714"
  alt="The beautiful MDN logo." width="25%"
  >  
</figure>
</p>


***
## Example connections
Image below shows example of connecting the sensors to the main MCU with the breadboard.



<figure align="center">
  <img
  src="https://github.com/LatexB/iot-feather-M01/assets/95683261/c9453939-b7b3-4266-8658-8daf2083e35b"
  alt="The beautiful MDN logo." width="55%"
  >  
</figure>

