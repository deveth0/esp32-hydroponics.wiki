# ESP32 Hydroponics
![logo](https://user-images.githubusercontent.com/1718655/235879466-093d8c52-8575-4717-91ee-c37e92816acd.png)

Based on some research and other projects I decided to build a Controller for a Hydroponics system that can be used indoor and outdoor to control an NFT hydroponic system. 

The basic concept is to remove all soil and replacing it with a nutrient liquid that provides all required nutrients and whatever. The solution needs to be replaced on a regular base to ensure rapid and healthy plant growth.

More on NFT: https://smartgardenguide.com/nft-hydroponics/

Usually it's not required to leave the pump on for longer periods but only for short bursts where the solution is replaced. This reduces the noise level, power usage and makes the whole system way easier to maintain.

A few years ago the german "Make Magazin" published an article on this topic: https://www.heise.de/select/make/2021/1/2033515044950738204
All code can be found on github, but it's quite rudimentary and does only include a temperature sensor but no monitoring for the solvent or MQTT messaging.

## Features

* Measure pH Value, TDS (part-per-million), water temperature and air temperature
* Check water level
* report all values to MQTT (e.g. for homeassistant)
* Configuration for pump depending on temperature (interval + duration)
* Web-Ui with all configs and a dashboard

![esp32-hydroponics-homeassistant](https://user-images.githubusercontent.com/1718655/229316329-83d98451-47a3-4e1f-a079-97a54855acdc.png)
