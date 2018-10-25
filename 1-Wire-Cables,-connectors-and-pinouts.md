This page summarizes the factors behind choice of cabling, connectors and pinouts for connecting 1-Wire Master and slave nodes as well as network topology.

1-Wire networks kan work with almost any cables and topology (bus, star, bus+stubs) as long as the overall cable length is short (a few meters).
For longer networks, running tens or even hundreds of meters, you need to take many factors into account before deciding on topology, cabling and termination. As a general rule, you should avoid star topology, and stick to a basic bus topology, or a bus with nodes located off short stubs. Use Category 5 (or higher) cabling – the same you typically use for ethernet – and use the right cable cores (twisted pairs), for the right 1-Wire signals and power. Doing that, you can be fairly certain to minimize bus/network errors.

At [References section](#References) of this page, I have included links to valuable resources on 1-Wire network topology, cabling, termination (connectors and pinouts) and drivers.

## Using RJ12 (RJ11) connectors and telephony wiring

For limited network sized with a total cable length up to 20 meters, telephone wiring (typically using twisted pair, solid core, permanent wiring and flat, parallel multi-core connection cables with RJ12 (6P6C: 6 position, 6 connection) or RJ11 (6P4C: 6 position, 4 connection) connectors can be used.

The proposed pinout for the RJ12/RJ11 connector is:

| RJ Pin | 1 | 2 | 3 | 4 | 5 | 6 |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: |
| **IDC cable color** | white | black | red | green | yellow | blue |
| **Twisted cable pairs** | 3 | 2 | 1 | 1 | 2 | 3 |
| **RJ12** | Regulated +5VDC, <50MA | Power Return (Ground) | One Wire Data (OWIO) | One Wire Return (OWRTN) | NC | Unregulated +Supply <500ma |
| **RJ11** | NC \*1 | Power Return (Ground) | One Wire Data (OWIO) | One Wire Return (OWRTN) | NC | NC \*1 |

1. \*1 Pins 1 and 6 are NOT available (connected) in RJ11 connectors and -wiring
1. NC: Not Connected
1. Source: DALLAS ONE-WIRE RJ11/12/14 CONNECTOR STANDARD

It is evident from the above standard, that RJ11 connectors and/or wiring can *only* be used for networks exclusively populated with parasitic powered 1-Wire slave nodes.

## Using RJ45 connectors and RJ45 wiring

The proposed pinout for the RJ45 connector is:

| RJ45 Pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **[TIA/EIA-568](https://en.wikipedia.org/wiki/TIA/EIA-568) T568B cable color** | orange/white | orange | green/white | blue | blue/white | green | brown/white | brown |
| **Twisted cable pairs** | 2 | 2 | 3 | 1 | 1 | 3 | 4 | 4 |
| **TODO** |

# References

1. [A Guide to the 1WRJ45 Standard (www.1wire.org, 2004, 5 pages)](http://www.opencircuits.com/images/a/a3/A_Guide_to_the_1WRJ45_Standard.pdf) is a comprehensive guide and recommendation for the use of RJ11/RJ12 and RJ45 on 1-Wire networks
1. [A design guide for the layman: understanding, designing and building MicroLan (1-Wire) networks (2004, 95 pages)](http://dutta.csc.ncsu.edu/iot_spring17/wrap/1-Wire-Design%20Guide%20v1.0.pdf) comprehensive guide to 1-Wire network wiring and electrical signals
1. [1-Wire® Extended Network Standard (MAXIM APP3925, 2006, 5 pages)](https://pdfserv.maximintegrated.com/en/an/AN3925.pdf)
1. [1-Wire Application Guide (midon design, 2009)](http://www.midondesign.com/Documents/1-WireApplicationGuide103.pdf)
1. [DALLAS ONE-WIRE RJ11/12/14 CONNECTOR STANDARD (Dallas, 2001)](http://davidbray.org/onewire/Owstd.pdf)
