# Use the Expressif ESP8266 as WiFi to USART/RS485 Brdige

The Expressif ESP8266 is a very popular WiFi module that offer good performances with low price, is supported in Souliss as a standalone device, running the complete framework on the device itself. The ESP8266 has been introduced on the market mainly as a WiFi to USART bridge and in this guide is shown how to use it in bridge configuration with Souliss.

## Introduction

Assume the following scenario, you have some Arduino boards based on AVR microcontroller and you would run Souliss and connect those board to your WiFi network using the ESP8266 module. To get this result we have to consider the ESP8266 as a node of the Souliss network and not a simple WiFi to USART bridge. The networking layer of Souliss will route frames as required.

## Network Addressing

The following network address scheme shall be used

| Node ID | Node Type | Node Description | IP Address | vNet Address M3 | vNet Address M5 |
|:---:|---|---|:---:|:---:|:---:|
|0| Arduino AVR with W5100 | Gateway Node |  192.168.1.77 | 0xAB01 | - |
|1| ESP8266 | Bridge Node | DHCP | 0xAB02 | 0xD001 |
|2| Arduino AVR | Peer Node | - | - | 0xD002 |
|3| ESP8266 | Bridge Node | DHCP | 0xAB03 | 0xD101 |
|4| Arduino AVR | Peer Node | - | - | 0xD102 |

The nodes with ID 0, 1 and 3 have to be connected in the same LAN network (Ethernet and WiFi) and communicate using the *IP Broadcast*. Nodes with ID 1 and 2 are connected via USART (crossing TX-RX, and GND), same for 3 and 4.

**Configuration Options**

The following configuration option shall be applied

| Node ID | Node Type | Node Description | Configuration Options |
|:---:|---|---|---|
|0| Arduino AVR with W5100 | Gateway Node | *Gateway, IPBroadcast* |
|1| ESP8266 | Bridge Node | *SuperNode, IPBroadcast, usart* |
|2| Arduino AVR | Peer Node | *usart* |
|3| ESP8266 | Bridge Node | *SuperNode, IPBroadcast, usart* |
|4| Arduino AVR | Peer Node | *usart* |

## Example Sketch

The following example can be used to configure your sketches

```C
```

## Use of RS485

The same software configuration can be used in case of connection via RS485 between the ESP8266 and the AVR microcontrollers, this require a specific RS485 transceiver and the configuration of the TXENABLE pin. Refer to the [transceiver connection](Transceiver Connection) for details.