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

**Gateway**

```C
// Configure the framework
#include "bconf/StandardArduino.h"          // Use a standard Arduino
#include "conf/ethW5100.h"                  // Ethernet through Wiznet W5100
#include "conf/Gateway.h"                   // The main node is the Gateway
#include "conf/IPBroadcast.h"               // Use IP Broadcast Communication

// Include framework code and libraries
#include <SPI.h>
#include "Souliss.h"

// Define the network configuration according to your router settings
uint8_t ip_address[4]  = {192, 168, 1, 77};
uint8_t subnet_mask[4] = {255, 255, 255, 0};
uint8_t ip_gateway[4]  = {192, 168, 1, 1};
#define myvNet_address  ip_address[3]       // The last byte of the IP address (77) is also the vNet address
#define myvNet_subnet   0xFF00
#define myvNet_supern   Gateway_address

void setup()
{   
    Initialize();
    
    // Set network parameters
    Souliss_SetIPAddress(ip_address, subnet_mask, ip_gateway);
    SetAsGateway(myvNet_address);                                   // Set this node as gateway for SoulissApp  

    // Set IPBroadcast vNet Address    
    SetAddress(0xAB01, 0xFF00, 0x0000);

    // This node as gateway will get data from the Peer
    SetAsPeerNode(0xD002, 1);
    SetAsPeerNode(0xD102, 2);
}
```

**WiFi Bridge**

```C
// Configure the framework
#include "bconf/MCU_ESP8266.h"              // Load the code directly on the ESP8266
#include "conf/SuperNode.h"                   // The main node is the Gateway, we have just one node
#include "conf/usart.h"                      // USART 
#include "conf/IPBroadcast.h"

// **** Define the WiFi name and password ****
#define WIFICONF_INSKETCH
#define WiFi_SSID               "mywifi"
#define WiFi_Password           "mypassword"    

// Include framework code and libraries
#include <ESP8266WiFi.h>
#include <EEPROM.h>
#include "Souliss.h"

void setup()
{   
    Initialize();

    // Connect to the WiFi network and get an address from DHCP
    GetIPAddress();                           
    SetAsGateway(myvNet_dhcp);       // Set this node as gateway for SoulissApp  

    // This is the vNet address for this node, used to communicate with other
    // nodes in your Souliss network
    SetAddress(0xAB02, 0xFF00, 0xAB01);
    SetAddress(0xD001, 0xFF00, 0x0000);
}

void loop()
{
    ...

    FAST_BridgeComms();
}
```

**Peer**

```C
// Configure the framework
#include "bconf/StandardArduino.h"          // Use a standard Arduino
#include "conf/usart.h"                     // USART 

// Include framework code and libraries
#include <SPI.h>
#include "Souliss.h"

void setup()
{   
    Initialize();
    
    // Set network parameters
    SetAddress(0xD002, 0xFF00, 0xD001);      
}

void loop()
{
    ...

    FAST_PeerComms();

    START_PeerJoin();
}
```

### Static routing paths versus dynamic ones

The examples provided use **dynamic** routing paths through the ```START_PeerJoin()``` that broadcast the node information, the broadcasted frame goes through the *Bridge* node and reach the *Gateway*. In this way the *Gateway* knows that an *USART/RS485 Peer* exist and is placed behind the *Bridge* node, so updates accordingly its routing table.

You can of course define a routing path at compile time, simply specifying that networks *0xD000* and *0xD1000* are behind the relevant *Bridge* nodes. The following code in the ```setup()``` of the *Gateway* does the job:

```C
RoutingTable(0xAB02, 0xD000, 0);
RoutingTable(0xAB03, 0xD100, 1);
```

## Use of RS485

The same software configuration can be used in case of connection via RS485 between the ESP8266 and the AVR microcontrollers, this require a specific RS485 transceiver and the configuration of the TXENABLE pin. Refer to the [transceiver connection](Transceiver Connection) for details.