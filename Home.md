# Welcome to the OneWireHardware wiki!

This repository contains documentation on a planned range of low cost networking devices for [1-Wire](https://www.maximintegrated.com/en/app-notes/index.mvp/id/1796) networks.

## Supporting other network types

The hardware design allows Slave device hardware to be adapted to work as slaves on other (similar) network types via a small network adapter PCB that includes a connector (pin header, Modular (RJ), screw terminal block or similar) to the network wiring. It should be noted, however, that a change of network connection hardware would also require a change to the firmware to support the network protocol.

Network adapters for these networks are being considered.
* [RS485 Modbus](http://www.yoctopuce.com/EN/article/a-quick-tutorial-on-rs485-and-modbus)
* [I2C (TWI)](https://www.i2c-bus.org/alternatives/)
* [LIN bus](https://en.wikipedia.org/wiki/Local_Interconnect_Network)

# Software Support

* A number of implementations exist for [[Software Emulation of 1-Wire Slave devices]]
* [[Task Scheduler]] candidates
* [[Other Libraries]]
* [Docygen](https://github.com/doxygen/doxygen) generated code documentation
* [[Unit Testing]] framework candidates

# 1-Wire devices

* [[1-Wire Planned Products]]
* [[1-Wire Cables, connectors and pinouts]]

# I2C (TWI) devices

TBD

# MODBUS over RS485 devices

# LIN bus devices

TBD

# References

1. [A Guide to the 1WRJ45 Standard](http://www.opencircuits.com/images/a/a3/A_Guide_to_the_1WRJ45_Standard.pdf) (www.1wire.org, 2004, 5 pages) is a comprehensive guide and recommendation for the use of RJ11/RJ12 and RJ45 on 1-Wire networks
1. [A design guide for the layman: understanding, designing and building MicroLan (1-Wire) networks](http://dutta.csc.ncsu.edu/iot_spring17/wrap/1-Wire-Design%20Guide%20v1.0.pdf) (2004, 95 pages) comprehensive guide to 1-Wire network wiring and electrical signals
1. [1-Wire® Extended Network Standard](https://pdfserv.maximintegrated.com/en/an/AN3925.pdf) (MAXIM APP3925, 2006, 5 pages)
1. [1-Wire Application Guide](http://www.midondesign.com/Documents/1-WireApplicationGuide103.pdf) (midon design, 2009)
1. [DALLAS ONE-WIRE RJ11/12/14 CONNECTOR STANDARD](http://davidbray.org/onewire/Owstd.pdf) (Dallas, 2001)
