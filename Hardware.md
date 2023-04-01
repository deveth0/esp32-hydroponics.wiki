# Hardware

## What you need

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