# Cloud IDE

In order to simplify the development process, we have set up a cloud IDE that you can find [here](http://ardunet.pmclab.fr/).

## Dependencies

We have made a simple tool based on esptool to upload your sketch on the device. You will need: 
* Up to date FTDI drivers
* Python > 2.7 and < 3.0
* PySerial ([How to install PySerial](https://learn.adafruit.com/arduino-lesson-17-email-sending-movement-detector/installing-python-and-pyserial))
* [ArdunetTool](https://github.com/Karang/Ardunet/tree/master/ArdunetTool)

## How to start

Just launch Ardunet.py (on Windows) or start.sh (mac osx, linux) and log in. When you'll click on connect with your esp8266 module connected, you should see it in the list. You can then compile and upload your sketch. You will find many exemples to get started in the exemple menu.