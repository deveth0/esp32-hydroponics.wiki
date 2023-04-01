# Hardware

## What you need

* 1x ESP32 D1 Mini
* 1x 5V pH Sensor (e.g. [DFRobot Gravity Meter Kit v2](https://www.berrybase.de/dfrobot-gravity-analoger-ph-sensor/meter-kit-v2)) 
* 1x 5V TDS Sensor (e.g. https://www.amazon.de/dp/B08KXRHK7H)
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

## Calibration of pH Sensor

You need to calibrate your pH Sensor to at least one known value (usually around 7.0). To do so, purchase a liquid with a known pH value and put the sensor inside. Afterwards adjust the poti so that the read value matches the expected one.

The following Sketch outputs the pH value and simplifies the process:

```
const int potPin=32;
float ph;
int Value=0;


// 3.5v => 7.8
// 4v => 2.4

void setup() {
  // put your setup code here, to run once:
  Serial.begin(115200);
  pinMode(potPin,INPUT);
  pinMode(27,OUTPUT);
  digitalWrite(27, HIGH);
  pinMode(33,OUTPUT);
  digitalWrite(33, HIGH);
  delay(1000);
}
 void loop(){
 
    Value= readAverage(potPin, 10);
    Serial.print(Value);
    Serial.print(" | ");
    float voltage=Value*(5.0/4095.0);
    ph=mapfloat(Value,4095/2,4095,14,0);
    Serial.print(Value);
    Serial.print(" => ");
    Serial.print(voltage);
    Serial.print(" => ");
    Serial.print(ph);
    Serial.println(" pH");
    delay(500);
 }

 float mapfloat(float x, float in_min, float in_max, float out_min, float out_max)
{
 return (x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min;
}

uint16_t readAverage(uint8_t pin, uint8_t number)
{
  uint64_t read = 0;

  for (uint8_t i = 0; i < number; i++)
  {
    read += analogRead(pin);
    delay(100);
  }
  return read / number;
}
```