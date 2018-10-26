This page details currently planned networking products for 1-Wire networks

# 1-Wire Infrastructure products

# 1-Wire Slave devices

* One or more 1-Wire I/O Slave devices providing one or more of each of the following ports:
  * Digital outputs (Open Drain, Half Bridge or full H-Bridge)
  * Digital outputs with PWM control, for driving LEDs, DC motors, Servo motors, Heating elements etc
    Full control of: PWM period, pulse-with or duty cycle, transitions from one pulse with or duty cycle to another.
  * [RGB LED Strip Light](https://en.wikipedia.org/wiki/LED_strip_light) controller, supporting [WS2812](https://cdn-shop.adafruit.com/datasheets/WS2812.pdf), [Neopixel](https://www.adafruit.com/category/168) and compatible devices)
  * Digital inputs (0V .. 5V) with high and low alarms
  * Analog inputs (0V .. 5V) with high and low alarms

The 1-Wire I/O Slaves devices are supplied with:
* Enclosure with external I/O ports accessible via 5.08 mm (0.2") pitch plug-in terminal blocks
* Power supplied via the 1-Wire bus power line, or via DC socket (7-18V) or Micro-USB socket (5V)
* Dual RJ connector for daisy chaining other 1-Wire devices
* Reset button
* Internal 6-pin ICSP connector for firmware update
* LEDs indicating...
  * Power
  * 1-Wire bus status
  * Status of each I/O port

# 1-Wire protocol adapters and bridges

* USB (Serial) to 1-wire Master Adapter
  Supporting a simple, terminal-like ASCII protocol for controlling and querying 1-Wire slaves. Can be used for testing, debugging or even automated control of 1-Wire slaves.
* 1-Wire Switch/Hub
  Providing similar functionality to 1-Wire switches/hubs based on the ([discontinued](https://www.maximintegrated.com/en/app-notes/index.mvp/id/4930)) [Maxim DS2409 MicroLAN Coupler](https://datasheets.maximintegrated.com/en/ds/DS2409.pdf)
  * [SIMAT Electronic Projects 1-Wire Hub](http://www.simat.org.uk/1whubv3.html)

# 1-Wire Prototyping and testing

* RJ12/RJ45 breakout PCB
* 1-Wire Prototyping module.
  A PCB with RJ12/RJ45 connector, ESD protection, DC input socket, 5V/3.3V regulator and a large prototyping area for thru-hole and SMD devices.
* Enclosure for 1-Wire Prototyping PCB
