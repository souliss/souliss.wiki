# Introduction

Communication between Souliss nodes is based on vNet a transport protocol that allow the handling of multiple communication interface and the routing and bridging between them, so each node has one or more addresses according to the table below

| Media | Range Start |  Range End |
|---|---|---|
| M1 – UDP/IP  |  0x0000 | 0x00FF |
| M1 – UDP/IP in User Mode | 0x0100 | 0x64FF |
| M2 - 2.4 GHz IEEE 802.15.4 | 0x6500 | 0xAAFF |
| M3 – UDP/IP Broadcast | 0xAB00 | 0xBBFF |
| M4 – Not Used | 0xBC00 | 0xCCFF |
| M5 – USART | 0xCE00 | 0xDFFF |

| Address | Description |
| --- | --- |
| 0xFF01 - 0xFCFF | Multicast address |
| 0xFDFF | Broadcast (that cannot be re-broadcasted) |
| 0xFEFF | Broadcast (that has been re-broadcasted) |
| 0xFFFF | Broadcast (that can be re-broadcasted) |

Each node can have one or multiple vNet address, Ethernet/WiFi nodes has additionally an IP address. The vNet protocol itself can be transported in UDP/IP frames, but has an its own addressing scheme.

Set a vNet address is simple as adding the following line of code in the ```setup()``` of your sketch, that line shall be included once for each vNet address that shall be assigned to a node.

```C
SetAddress(address,subnet, supernode); 
``` 

Nodes with multiple vNet address has multiple communication interface, details on the supported [network architectures](Supported Network Architecture) can give a better overview of the features provided by the networking layer of Souliss.

Examples of possible network configuration with the scope of extending the listening range of a wireless radio or providing routing between different communication interfaces (e.g.: Ethernet and RS485) are [available](Add Multipl Media).

## Nodes with Ethernet/WiFi Connectivity

Nodes with Ethernet or WiFi connectivity has one or more vNet addresses as well as an IP address and the relevant configuration, there are two configuration available for this case:

* **M1** vNet Address bonded with the IP Address
* **M3** vNet Address not bonded with the IP Address

Using the *M1* vNet interface result into a vNet address that equals the last byte of the IP address, all nodes are always assumed to be in the same broadcast domain with subnet mask 255.255.255.0, the result is a full relation between the two address. A node, starting from the vNet address on *M1* is able to compute the IP address and start an *unicast* communication based on UDP/IP that will carry vNet as payload.

Using the *M3* vNet interface result into a vNet address that isn't related to the IP address, in this case the nodes use a *broadcast* UDP/IP communication. The communication is in *unicast* on the vNet transportation, because each vNet frame has its own addresses.

In the possible configuration scenario you will always have at least one node on *M1* used to communicate with the [user interfaces](User Interfaces) and other nodes that can be either on *M1* or *M3*. Generally once configured an IP address, the framework setup automatically the relevant *M1* interface.

### Use of Ethernet nodes with static IP address (M1)

The ```SetIPAddress``` assign both IP address and vNet one for Media 1, so that with a single line of code the node is completely configured from the vNet point of view.

```C 
// Define the network configuration according to your router settings
uint8_t ip_address[4]  = {192, 168, 1, 77};
uint8_t subnet_mask[4] = {255, 255, 255, 0};
uint8_t ip_gateway[4]  = {192, 168, 1, 1};
#define myvNet_address  ip_address[3]       // The last byte of the IP address (77) is also the vNet address

void setup()
{   
    ...

     // Set network parameters
    SetIPAddress(ip_address, subnet_mask, ip_gateway);
    SetAsGateway(myvNet_address);   
}
```

In this example the node is also a [Gateway](Gateway) and the vNet address (*myvNet_address* match the last (it's the third, because array starts from zero) byte of the IP address) is passed.

### Use of Ethernet nodes dynamic static IP address (M1)

Some transceiver allows the use of DHCP to dynamically get an IP address, refer to the [hardware](Supported Hardware Platform) documentation to identify devices that support this feature. If supported, you do not longer need to specify an IP address, but

```C 
void setup()
{   
    ...
     // Get the address from the DHCP server (generally your router)
    GetIPAddress();
    SetAsGateway(myvNet_dhcp);   
}
```

As a general note, [SoulissApp](SoulissApp) is able to detect automatically the [Gateway](Gateway) and so you don't need to insert manually the IP address, is enough to start SoulissApp without an IP address and this will trigger the automatic detection.
On some Android phones this may not work, so you are required to identify your node using an external application, like Fing that shows all the nodes on the network and then set manually the IP address in SoulissApp.

### Remove dependency between vNet and IP address

In your network at least the [Gateway](Gateway) node shall use an address on Media 1, this because the [user interfaces](User Interfaces) communicate through that communication media over vNet. If there are more Ethernet / IP nodes they can either use a Media 1 or Media 3 address, where the difference is that Media 3 doesn't need a bind between the vNet and IP address.

Communication on Media 3 is through IP broadcast, nodes identify relevant packets using the vNet address included in the frame. This is generally useful if your nodes get an address through DHCP and so you cannot predict it while assign the vNet one.

In order to enable the use of Media 3, include ```#include "conf/IPBroadcast.h"``` as last of the available configuration options and then set a vNet address using ```SetAddress```.

### Dynamic Addressing

An automatic addressing feature is also available, in this case the [Gateway](Gateway) node acts as addressing server, providing a subnet and an address to nodes. Values are then stored in the EEPROM and reused each time. This features works for all medias and can be mixed in network that has also nodes with static vNet address assigned.

To enable the dynamic addressing use ```#include "conf/DynamicAddressing.h"``` configuration option and ```#include "EEPROM.h"```, then on the [Gateway](Gateway) node use ```SetAddressingServer();``` and assign an IP address if required. On the peer node that need to get an address:

```C
SetDynamicAddressing();
GetAddress();
```

It's mandatory to run the [erase](https://github.com/souliss/souliss/tree/friariello/examples/zeroconf/erase_ZeroConf) sketch before load your one, this ensure that the EEPROM is free from old data.

As result the Gateway will looks like
```C
// Configure the framework
...

#include "conf/DynamicAddressing.h"         // Use dynamic addresses

// Include framework code and libraries
#include <SPI.h>
#include "Souliss.h"
#include "EEPROM.h"

void setup()
{   
    Initialize();

    ...

    // Set network parameters
    Souliss_GetIPAddress();                         
    SetAsGateway(myvNet_dhcp);                                                     

    ...
}

```

On the Peer will looks like

```C
#include "conf/DynamicAddressing.h"         // Use dynamic address

// Include framework code and libraries
#include <SPI.h>
#include <EEPROM.h>
#include "Souliss.h"

void setup()
{   
    Initialize();
    
    ...

    // This board request an address to the gateway at runtime, no need
    // to configure any parameter here.
    SetDynamicAddressing();
    GetAddress();   
    
    ...
} 
```

The *Gateway* will keep the *Peer* address in the EEPROM and this makes the link persistent over reboot of the nodes, but a periodically refresh can be required with the code below:

```C
    EXECUTESLOW() { 
        UPDATESLOW();
         
        // Here we periodically check for a gateway to join
        SLOW_PeerJoin(); 
```

## An example of nodes with multiple address

The example below is referred to a node with both an Ethernet and a wireless RF interface:

```C
// Define the network configuration according to your router settings
uint8_t ip_address[4]  = {192, 168, 1, 77};
uint8_t subnet_mask[4] = {255, 255, 255, 0};
uint8_t ip_gateway[4]  = {192, 168, 1, 1};

// Set network IP parameters
Souliss_SetIPAddress(ip_address, subnet_mask, ip_gateway);
SetAsGateway(77);  // Use the last byte of the IP address if using a static IP address

Souliss_SetAddress(0x6501, 0xFF00, 0x0000);
```

A peer node that refers to the node defined before just needs to have wireless RF interface configured,

```C
Souliss_SetAddress(0x6502, 0xFF00, 0x6501);
```
## Arduino Ethernet Library compatibility mode for ATmega

Souliss doesn't use the standard Arduino Ethernet Library for several reasons, but for compatibility is offered the opportunity to run the methods from the Arduino Ethernet Library inside Souliss based sketches. This only works for the Ethernet controller Wiznet W5100/W5200/W5500, but isn't supported for Ethernet or WiFi transceiver based on uIP (Microchip ENC28J60 and MRF24WB0MA) and other IP devices not using Wiznet devices.

Start the compatibility mode require to include ```#include "conf/Webhook.h"``` as [configuration](Framework Configuration) parameter, once done is expected that all library based on Arduino Ethernet Library can work directly without or with minor modification. 

The only difference comparing it with a standard sketch is that Arduino Ethernet library is used in the setup of the IP address, this continue to follow what is previously described on this wiki page.

Have care, the Arduino Ethernet library support software based DHCP and DNS for AVR, those require large amount of RAM and FLASH. 