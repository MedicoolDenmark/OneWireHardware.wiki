# Welcome to the OneWireHardware wiki!

This repository contains documentation on a planned range of low cost networking devices for [1-Wire](https://www.maximintegrated.com/en/app-notes/index.mvp/id/1796) networks.

## Supporting other network types

The hardware design allows Slave device hardware to be adapted to work as slaves on other (similar) network types via a small network adapter PCB that includes a connector (pin header, Modular (RJ), screw terminal block or similar) to the network wiring. It should be noted, however, that a change of network connection hardware would also require a change to the firmware to support the network protocol.

Network adapters for these networks are being considered.
* [RS485 Modbus](http://www.yoctopuce.com/EN/article/a-quick-tutorial-on-rs485-and-modbus)
* [I2C (TWI)](https://www.i2c-bus.org/alternatives/)
* [LIN bus](https://en.wikipedia.org/wiki/Local_Interconnect_Network)

# 1-Wire Network

* [[1-Wire Planned Products]]
* [[1-Wire Cables, connectors and pinouts]]
* [[1-Wire Reference Documentation]]
* [[1-Wire Software Support]]

* A number of implementations exist for [[Software Emulation of 1-Wire Slave devices]]
* [[Task Scheduler]] candidates
* [[Other Libraries]]
* [Docygen](https://github.com/doxygen/doxygen) generated code documentation
* [[Unit Testing]] framework candidates


