# Introduction

A unique feature with Souliss is the automatic handling of multiple communication medias. For example you can have a node with an Ethernet interface and also want to use USART to RS485 (or any other one) one or enable a range extender for a remote wireless node.

There are several ways to have nodes with multiple interfaces depending on the features you are looking for, an extensive list is available in [Supported Network Architectures](Supported Network Architectures).

## Multiple Communication Media

The _SetAddress_ shall be used many times as the number of interfaces that need to be used.

```C
void SetAddress(U16 addr, U16 subnetmask, U16 mysupernode);
```

In this case you just need to define multiple addresses for the node and select proper compiling options.

An example with Ethernet and USART node will result in,
```C
SetAddress(0x0011, 0xFF00, 0x0000);  // Ethernet
SetAddress(0xCE01, 0xFF00, 0x0000);  // USART
```

Note that addresses are restricted as per following table, more details are available on [Supported Network Architectures](Supported Network Architecture) page

| Media | Range Start |  Range End |
|---|---|---|
| M1 – UDP/IP  |  0x0000 | 0x00FF |
| M1 – UDP/IP in User Mode | 0x0100 | 0x64FF |
| M2 - 2.4 GHz IEEE 802.15.4 | 0x6500 | 0xAAFF |
| M3 – UDP/IP Broadcast | 0xAB00 | 0xBBFF |
| M4 – Not Used | 0xBC00 | 0xCCFF |
| M5 – USART | 0xCE00 | 0xDFFF |

### Route frames to extend listening range

For wireless based nodes you may need to extend the listening range, so that a node repeats a frame addressed to a node too far away to be directly reached. In this case it is enough to define nodes over different subnet assuming that nodes on different subnets are not in the listening range.

As example, consider the following nodes:

| Node | Address / Subnet / SuperNode | Description |
| --- | --- | --- |
| Node 1 | 0x6501 / 0xFF00 / 0x0000 | SuperNode in subnet 0x6501 |
| Node 2 | 0x6601 / 0xFF00 / 0x0000 | SuperNode in subnet 0x6601 |
| Node 3 | 0x6602 / 0xFF00 / 0x6601 | Out of Node 1 listening range |

In this case Node 3 is out of listening range of Node 1, so it will route frames through Node 2 that acts as a wireless range extender as it's inbetween Node 1 and Node 3. The nodes 1 and 2 shall be configured as SuperNode.

In case of multiple nodes, ensure that VNET_SUPERNODE option is active on the bridge node adding ```#include "conf/SuperNode.h"``` at the beginning of your sketch, this will enable routing capability in that node. Please note that *SuperNode* shall always have the first address in its subnet (ending with 0x01) and each *SuperNode* needs a dedicated subnet, refer to [addressing](Addressing) for more details.

An example is available [here](example Radio range extender).

## Multi-hop routing configuration

Previous cases address situations where data shall be moved over no more than one bridging node, in that case the framework is able to transfer data without additional instructions, simply activating VNET_SUPERNODE option on the bridge node and adding ```#include "conf/SuperNode.h"``` at the beginning of your sketch, thus enabling routing capabilities on that node.

In some cases you may have more than one hop between nodes and this requires additional configuration. Basically the node itself doesn't know the communication path, so it shall be specified manually using

```C
U8 RoutingTable(U16 dest_path, U16 src_path, U8 index)
```
where the _src_path_ is the subnet to be reached and _dest_path_ is the node to route the frame to.

Let's consider three nodes as before, but in this case the gateway is not the Ethernet only node:
* A bridge node, with Ethernet and USART/RS485 (Ethernet vNet address 0x0012, USART vNet address 0xCE01)
* A node with USART/RS485 only (USART vNet address 0xCE02)
* A gateway node with Ethernet only (Ethernet vNet address 0x0011)

The gateway node cannot compute directly which is the path to communicate with the USART node. Using the RoutingTable you can specify which node shall be used by the gateway to bridge data to the RS485 network.

As example, bridging the 0xCE00 network through node 0x0012 is 
```C
RoutingTable(0x0012, 0xCE00, 0);
```

Applying this rule to the gateway will force it to send data to 0xCE00 network through 0x0012.

### Automatic path detection

Using the ```RoutingTable``` you can specify the network structure with a great granularity, specifying the required information to reach nodes within the network, as option nodes can declare them-self and this allow the SuperNodes to automatically create entries in the routing table.

Use the ```START_PeerJoin();``` in the *FAST* phases of *loop()* to let the node broadcast a *join* frame until it receives a subscription from the [Gateway](Gateway). The same broadcast frame is used by all SuperNode to understand where the node is located in the network and the path to reach it.
In order to refresh periodically the routing table of SuperNodes the use of ```SLOW_PeerJoin();``` in the *SLOW* phases of *loop()* is required.

Generally only bridging data with a SuperNode that has Ethernet/WiFi with *M1* and/or *M3* allow the automatic detection of the path, because frames carries also the address of the middle SuperNode in between and this allow the build of the routing table at runtime.

## Multiple segment of the same Media

For wireless and RS485 you can have multiple segment that are not directly interconnected, but are bridged through an Ethernet/WiFi node. In this case simply assign a new subnet for each segment and provide routing path where required.

An addressing scheme is shown below, nodes are bridged through **M3** and subnet *0xAB00* and each of the RS485 segment has its own subnet *0xD000* and *0xD100*.

| Node ID | Node Type | Node Description | IP Address | vNet Address M3 | vNet Address M5 |
|:---:|---|---|:---:|:---:|:---:|
|0| Arduino AVR with W5100 | Gateway Node |  192.168.1.77 | 0xAB01 | - |
|1| ESP8266 | Bridge Node | DHCP | 0xAB02 | 0xD001 |
|2| Arduino AVR | Peer Node | - | - | 0xD002 |
|3| ESP8266 | Bridge Node | DHCP | 0xAB03 | 0xD101 |
|4| Arduino AVR | Peer Node | - | - | 0xD102 |

If you are not using any automatic path detection (see below) your Gateway will not be able to recognize the two segments until adding a proper routing path that will instruct to route data for *0xD000* subnet trough *0xAB02* and *0xD100* through *0xAB03*.

An [example](ESP8266%20to%20RS485) is available.