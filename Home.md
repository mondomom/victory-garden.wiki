# Welcome to the victory-garden wiki!

## Microcontroller
  * I'll use a Raspberry Pi Pico W
  * find out I2C pins on Pi Pico - 
    * I2C0 SDA pin 1
    * I2C0 SCL pin 2
    * GND pin 3
    * 3.3V out pin 36
    * GP2 pin 4 (for LED - will become "pump on")

## Soil Sensor
  * capacitive soil sensor, I2C type - 5V?  3.3V?
  * https://learn.adafruit.com/adafruit-stemma-soil-sensor-i2c-capacitive-moisture-sensor/pinouts
  * AD0 or AD1?  Which one is default?  Do I want to have two sensors?
    The default address is 0x36, but you can select between 0x36 and 0x39 inclusive by shorting AD0 (to add 1 to the address) and/or AD1 (to add 2 to the address)



GND - power and logic ground

VIN - 3-5V DC (use the same power voltage as you would for I2C logic)

I2C SDA - there's a 10K pullup to VIN

I2C SCL - there's a 10K pullup to VIN

## Peristatic Pump
  * runs on 5V
  * I have a relay to run it, how to power the relay?
  * find the trailer power thingy!!

## Code Information
https://learn.adafruit.com/adafruit-stemma-soil-sensor-i2c-capacitive-moisture-sensor/python-circuitpython-test
  * Before continuing make sure your board's lib folder has:

    *  adafruit_seesaw.mpy
    *  adafruit_bus_device