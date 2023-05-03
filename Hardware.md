# Hardware

## What you need

* 1x ESP32 D1 Mini
* 1x 5V pH Sensor (e.g. [DFRobot Gravity Meter Kit v2](https://www.berrybase.de/dfrobot-gravity-analoger-ph-sensor/meter-kit-v2)) 
* 1x 5V TDS Sensor (e.g. [Gravity: Analog TDS Sensor/ Meter for Arduino](https://www.dfrobot.com/product-1662.html))
* 1x Analog Signal Isolator to prevent mixup between TDS + pH Sensor values (e.g. [Gravity: Analog Signal Isolator](https://www.dfrobot.com/product-1621.html))
* 1x DS18B20 Sensor (waterproof, e.g. https://www.amazon.de/dp/B075FV3PQR)
* 1x BMP280 breakout board (e.g. https://www.amazon.de/dp/B07FS3QQFH)
* 1x HC-SR04 Ultrasonic sensor (e.g. https://www.amazon.de/dp/B07MPZR59P)
* 1x MP1584EN Buck converter (e.g. https://www.amazon.de/dp/B07MY2XP21)
* 3x N-Channel logic level Mosfets (e.g. IRL3103)
* 1x Flyback diode (e.g. SR560 or larger)
* 3x 1k Ohm resistors
* 3x 10k Ohm resitors
* a few connectors if you want to build a modular board (2, 3 and 4 pin versions, e.g. JST XH type)
* cables
* 12V pump (e.g. https://www.amazon.de/dp/B09F935J19)
* 12V 3A power supply (e.g. https://www.amazon.de/dp/B07RXC57NB)
* connectors for the power supply and pump
* a few leds and resistors for status on the Mosfets(optional)
* empty PCB (at least 50mmx70mm)

## Building the board

Solder all the stuff together. Before adding the MP1584EN buck converter, check it's output as it provides more than 5V out of the box. Adjust the output voltage to 5V for your ESP32 and continue.

