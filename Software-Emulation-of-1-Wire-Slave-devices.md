A number of 1-Wire Slave emulation libraries exist:

* [Arduino-OWI](https://github.com/mikaelpatel/Arduino-OWI), [forked by Medicool](https://github.com/MedicoolDenmark/Arduino-OWI) for [Multi Personality Support](https://github.com/MedicoolDenmark/Arduino-OWI/wiki/Multiple-Personality-Slaves)
  * Complete Master/Slave implementation.
  * Includes emulation of [DS18B20](https://github.com/MedicoolDenmark/Arduino-OWI/blob/MultiPersonalitySlave/examples/Slave/DS18B20/DS18B20.ino)
  * Supports Arduino TBD MCU platforms
* [OneWireHub](https://github.com/orgua/OneWireHub)
  * Slave-only implementation
  * Supports simultaneous emulation of 32 Slave devices
  * Includes emulation of [24 existing 1-Wire Slave devices](https://github.com/orgua/OneWireHub#implemented-slaves)
  * Supports Arduino TBD MCU platforms
* [OneWireArduinoSlave](https://gitea.youb.fr/youen/OneWireArduinoSlave)
  * Slave-only implementation
  * Includes emulation of [DS18B20](https://gitea.youb.fr/youen/OneWireArduinoSlave/src/branch/master/examples/FakeDS18B20)
  * [Compatible with](https://gitea.youb.fr/youen/OneWireArduinoSlave/src/branch/master/extras/documentation.md) Arduino UNO (ATMEGA328)
* [Memory Emulation Using 1-Wire® Communication Protocol](http://www.ti.com/lit/ug/tidual9a/tidual9a.pdf)
  Specifically targetted EEPROM emulation using the Texas Instruments [MSP430 MCU](http://www.ti.com/lit/an/slaa628/slaa628.pdf)
