This page details currently planned networking products for 1-Wire networks

# __1-Wire I/O Slave Devices (Sensors and Actuators)__

A range of 1-Wire I/O Slave devices providing one or more of each of the following I/O ports:
* Outputs
  * Digital outputs (Open Drain, Half Bridge or full H-Bridge)
  * Digital outputs with galvanic isolation (SPDT/DPDT Relay)
  * Digital outputs with PWM control, for driving LEDs, DC motors, Servo motors, Heaters etc
    Full control of: PWM period, pulse-with or duty cycle, transitions from one pulse with or duty cycle to another.  
    Possible output driver: [DRV8848 Dual H-Bridge Motor Driver](http://www.ti.com/lit/ds/symlink/drv8848.pdf) (20V, 2A, short circuit and temperature protected with alarm feedback).
  * Single wire [RGB LED Strip Light](https://en.wikipedia.org/wiki/LED_strip_light) controller, supporting [WS2812] (https://cdn-shop.adafruit.com/datasheets/WS2812.pdf), [Neopixel](https://www.adafruit.com/category/168) and 
compatible devices)
  * Buzzer (with tone control: constant, period and intermittent sound. Single or dual frequency)
* Inputs
  * Digital inputs (0V .. 5V) with high and low alarms
  * Analog inputs (0V .. 5V) with high and low alarms
  * Pulse Counters/Timers (anemometers etc)
    Providing information about number of pulses, average/minimum/maximum pulse period and duration
  * Single wire Hygrometer (Humidity) and Temperature Sensors ([DHT11/DHT22/AM2302 and compatible](http://www.kandrsmith.org/RJS/Misc/Hygrometers/calib_many.html))
* Other interfaces
  * EEPROM Storage (1024 bytes in xx pages)
    TI have published a design note using an MSP430 FRAM device for 1-wire EEPROM emulation: [Memory Emulation Using 1-Wire® Communication Protocol](http://www.ti.com/lit/ug/tidual9a/tidual9a.pdf)
  * RTC Real Time Clock with battery back up

The 1-Wire I/O Slave devices will potentially have all these features:
* Supplied as a complete plug-and-play product in an enclosure with wall-mounts
* All I/O ports are accessible via 5.08 mm (0.2") pitch plug-in terminal blocks
* Power supply via the 1-Wire bus power line, or via DC socket (7-18V) or Micro-USB socket (5V)
* Dual RJ45 (or RJ12) connector for easy daisy chaining of other 1-Wire devices
* LEDs indicating...
  * Power
  * 1-Wire bus status
  * Status of each I/O port
* Reset button
* Internal 6-pin ICSP pin header for firmware update
* Inputs, outputs and storage is implemented by emulating command APIs of existing 1-Wire Slave devices, if possible. This allows existing device drivers to be used, reducing the development effort by an order of magnitude

# 1-Wire HMI (Human Machine Interface) module (Display, Buzzer and Buttons)

* An LCD display with backlighting, containing 20 x 4 or 16 x 2 ASCII characters
* Backlighting can be controlled (on, off, flashing and dimming)
* Buzzer for getting attention (Single-, constant- or periodic beep)
* 4 tactile switches allowing user feedback (yes, no, alarm, cancel etc)

# 1-Wire Protocol Converters, Adapters, Bridges, Hubs, Switches

* __USB (Serial) to 1-wire Master Adapter__  
  Supporting a simple, terminal-like ASCII protocol for controlling and querying 1-Wire slaves. Can be used for testing, debugging or even automated control of 1-Wire slaves.
* __1-Wire Switch (Hub)__  
  Providing similar functionality to 1-Wire switches/hubs based on the [discontinued](https://www.maximintegrated.com/en/app-notes/index.mvp/id/4930) [Maxim DS2409 MicroLAN Coupler](https://datasheets.maximintegrated.com/en/ds/DS2409.pdf)
  * [SIMAT Electronic Projects 1-Wire Hub](http://www.simat.org.uk/1wirehub.html)
  * [SIMAT Electronic Projects 1-Wire Hub version 3](http://www.simat.org.uk/1whubv3.html) 
  * [OWFS Hubs](http://owfs.org/index.php?page=hubs) 
* __1-Wire to I2C (TWI) gateway__  
  Allows a 1-Wire master to control I2C Slave devices. Provides the ability to control I2C devices (sensors, AD converters etc) located far away from a (1-Wire Master) host.  
  A similar bridge product (now retired): [1-Wire to Qwiic Bridge - DS28E17](https://www.sparkfun.com/products/retired/14291)
* __I2C (TWI) to 1-Wire gateway__  
  Allows an I2C master to control 1-Wire slave devices
* __Galvanically Isolated 1-Wire bridge__  
  Possibly using the [ISO154x Low-Power Bidirectional I2C Isolators](http://www.ti.com/lit/ds/symlink/iso1541.pdf)
  Probably made available on one downstream port in the _1-Wire Switch (Hub)_

# 1-Wire complex modules
* __1-Wire PID Controller__

# 1-Wire Prototyping and testing

* __RJ12/RJ45 breakout PCB__
  * [RJ12 socket dimensions](https://www.futurlec.com/Pictures/MODS6W4W.gif)
  * [RJ45 socket dimensions](https://www.futurlec.com/Pictures/MODS8W8W.gif)
* __1-Wire Prototyping module__  
  A PCB with room for RJ12/RJ45 connector, ESD protection circuits, DC input socket Jack (5.5/2.1 mm), Micro-USB socket, 5V/3.3V regulator and a large prototyping area for thru-hole and SMD devices.
* __Enclosure for 1-Wire Prototyping PCB__
