# Setup

## Wifi

As soon as you plugin the ESP32 after installation, it open up an Accesspoint. Usually a capture portal opens if you connect, if this does not happen, simply access the Webui on http://4.3.2.1.

<img src="https://user-images.githubusercontent.com/1718655/235871287-cc7f7b2e-36c6-4c26-be05-1ccba18617de.png" width="300">

## MQTT

You can find the MQTT configuration here: 
`http://YOUR_DEVICE_IP/settings/mqtt.html`

Add all required values, click save and check Homeassistant for the new device.

<img src="https://user-images.githubusercontent.com/1718655/235871312-24e0dedb-fdaf-432f-a85d-ee30aa9af9bb.png" width="300">

## Sensors & Tank

Before using the application, you need to provide some insights into your setup for the sensors to work:
`http://YOUR_DEVICE_IP/settings/sensors.html`

| Name  | Description  |
|---|---|
| PH Acid Voltage (4.0 pH)  | Voltage measured in 4.0 pH liquid   |
| PH Neutral Voltage (7.0 pH) | Voltage measure in 7.0 pH liquid  |
|||
| Temperature Adjustment| Offset ambient temperature (to calibrate the BMP/BME280) |
| Water Temperature Adjustment| Offset water temperature|
|||
|Tank Width| Width of your tank in cm|
|Tank Height| Height of your tank in cm|
|Tank Lenght|Length/depth of your tank in cm|
|||
|Min Water level (cm)| Minimal water level required to start pump|
|Max difference duringpump cycles (cm)| Maximum slop of water level during pump (used for emergency stops on leakage)|
|||
|Number of measurements| Number of measurements used to calculate average value|
|Temperature Interval| Interval between temperature measurements (seconds) |
|Distance Interval| Interval between distancemeasurements (seconds) |
|PH - TDS Interval| Interval between PH / TDS measurements (seconds) |
|PH On Time| Preheat period for PH Sensor (seconds) |
|TDS On Time| Preheat period for TDS Sensor (seconds) |

<img src="https://user-images.githubusercontent.com/1718655/235871394-629de2eb-8efe-4b87-a417-727974d0d6cf.png" width="300">
<img src="https://user-images.githubusercontent.com/1718655/235871396-435bf848-532b-4685-a8dd-7d2776cdcec7.png" width="300">


## Pump

| Name  | Description  |
|---|---|
| Enable Pump  | Enable / Disable pump  |

Furthermore you need to configure the interval and duration of different pump cycles (based on temperature).

<img src="https://user-images.githubusercontent.com/1718655/235871500-6a61bb44-d2cd-4003-b585-22dc68b4242a.png" width="300">
