# Introduction #

Inside a distributed network like the Souliss one, it can be sometimes useful to be able to collect data into a single point. This is in contrast with the distributed architecture, but gives freedom for some application.

The Gateway is used only for the user interfaces that get all data without a prior knowledge of the network itself; the result is a distributed network for the execution of logic, but data collection is centralized and flowing from a single node to an user interface.

## Configuring a Gateway ##

The Gateway functionality can be enabled using the followinig configuration files, all contained in ```conf/``` folder

| Filename | Description |
| --- | --- |
| Gateway.h | Enable Gateway |
| Gateway_wPersistence.h | Enable Gateway and full data persistence |
| Gateway_wLastin.h | Enable Gateway and partial data persistence |
| RuntimeGateway.h | Allow the node to be set as Gateway or not at runtime |

As example, the following configuration file (on top of your sketch) is enough to **enable a standard Gateway**   

```C
#include "conf/Gateway.h"
```

A Gateway selected node is able to collect data from other nodes via MaCaco on an event basis, data isn't stored, it just goes through the Gateway to the user interfaces (like [SoulissApp](SoulissApp)) that have subscribed to it.
To locally store data from other nodes and serve them through the interfaces, use Persistence and LastIn mode, otherwise only data owned by the node is available.

### Define the Gateway at run-time

In some other cases it could be useful to enable the Gateway behavior at run-time, for example defining a backup node to act as a Gateway only if the main one is off-line. The following configuration applies:

```C
#include "conf/RuntimeGateway.h"
```

The **RuntimeGateway** option is mostly similar to the standard **Gateway** but it does not set by default the node as **SuperNode**; this is a configuration setting to be applied at compile time that just requires you to add ```#include "conf/SuperNode.h"``` when needed. Enable the **SuperNode** option only if your node uses multiple communication media.

The node starts behaving as a *Gateway* if ```SetAsGateway(address_of_the_gateway)``` is called, and stops with ```RemoveAsGateway()```, you can know if the node is actually set as *Gateway* using ```GetAsGateway()``` function.

### Automatic switch-over between Gateways

In order to increase the reliability over hardware faults, you can setup two nodes as **Gateway** and create an automatic switch-over. In this configuration is **mandatory** that both the *Gateway* has no typical configured and share the same *Peer* list, so **Dynamic Addressing** is not available if multiple *Gateway* are used.

In the **main** *Gateway* add:

```C
FAST_21110ms() publish(Notify_GatewayAlive);
```

In the **backup** *Gateway* listen for the *Notify_GatewayAlive* topic:

```C
void loop()
{
  ...

  FAST_GatewayComms();
  
  // Just after processing the communication look for the alive topic
  if(subscribe(Notify_GatewayAlive)) RemoveAsGateway();
  else SetAsGateway(address);

  ...
}
```

The **address** as parameter of SetAsGateway is the address of the node itself.

# Persistence Mode #

The Persistance Mode is an available functionality for Gateway nodes that makes them able to store data coming from all the network; that data can later be served using polling protocol as per active Interfaces.

If the Persistence Mode is active, the static use of RAM will increase drastically according to the number of NODES and SLOT configured in your network. 

As rule of thumb, the RAM usage growth can be calculated as (refer to [MaCacoCfg.h](https://github.com/souliss/souliss/blob/friariello/conf/frame/MaCacoCfg.h)

```C
increasedRAM = 2 * MaCaco_SLOT * MaCaco_NODES
```

(Nodes, Slot) | Increase in RAM
--- | ---
30, 35 | 1500 bytes
45, 24 | 2160 bytes
70, 4 | 560 bytes
8, 10 | 160 bytes

By default, the number of nodes and slot is set as (45, 24) and in this case the increase of RAM is of 2160 bytes. In order to run the Persistence mode with this number of nodes and slot, a microcontroller with more than 4 Kbytes of RAM is required, like the cheap [ESP8266](Supported%20Hardware#supported-cores).

If you are using a microcontroller with less RAM, you can reduce the number of nodes and slot to fit the needed RAM into the limits. 

## Retrieve data in Persistence Mode 

Once data is collected on the gateway, it can be used by [Interfaces](Interfaces) or any other custom code running on the gateway.

Using _pTypical(node, slot)_ and _pOutput(node, slot)_ considering that _node_ number _0_ is the Gateway itself, and all the other nodes are in the same order has seen in [SoulissApp](SoulissApp) or defined in the Gateway using *SetAsPeerNode()*.  

```C
#define	pTYP                    MaCaco_P_TYP_s
#define	pOUT                    MaCaco_P_OUT_s
#define	pTypical(node,slot)     memory_map[pTYP+slot+(node*MaCaco_NODES*MaCaco_SLOT)]
#define	pOutput(node,slot)      memory_map[pOUT+slot+(node*MaCaco_NODES*MaCaco_SLOT)]
```

Even if data are always available, you could use triggers to identify changed data using

```C
if(Persistence_IsData(node)) {
  // Data in node with number id are changed and available as pOutput(node, slot)
  ...

  // Once completed flag data as used
  Persistence_ClearData(node);
}
```

# LastIn Mode

The LastIn Mode is a functionality available on Gateway nodes that stores the last incoming data, then offers it for further processing via Interfaces. **It suits the needs of event-based** (rather than polling) **interfaces** and can be used to intercept data and pushing them to external interfaces, like a cloud service or others.

The LastIn Mode has been designed to easily transfer few data, it doesn't suit an intensive data use. Using the LastIn Mode there is a lower RAM usage if compared to Persistance one, as rule of thumb the RAM usage growth can be calculated as
```C
increasedRAM = MaCaco_L_BUFSIZE + MaCaco_SLOT * MaCaco_L_BUFSIZE
```

With default configuration the number of data frames stored (MaCaco_L_BUFSIZE) is 5.

(Nodes, Slot) | Increase in RAM
--- | ---
30, 35 | 180 bytes
45, 24 | 125 bytes
70, 4 |  25 bytes
8, 10 | 55 bytes

## Retrieve data in LastIn Mode 

The LastIn Mode is a queue that fits a number of nodes equal to MaCaco_L_BUFSIZE, new data overwrite the older ones. Data transferred by Peer nodes to the Gateway in subcription, are then stored in the LastIn buffer until used or overwritten, for this reason the best is check for data just after the data processing of the Gateway.

Assuming that you are looking for the value in *node 1, slot 2*:

```C
#include "conf/Gateway_wLastin.h"

uint8_t value_node1_slot2=0;
float   value_node1_slot4=0;

setup() {

  ...

}

loop(){

  ...
  
  FAST_GatewayComms();

  FAST_90ms() {
    if(LastIn_IsData(1)) {
      value_node1_slot2 = LastIn_GetData(1, 2);
      value_node2_slot4 = LastIn_GetAnalog(1, 4);
      LastIn_ClearData(1);
    }
  }
}
```

In this way the variable *value_node1_slot2* will be constantly updated with the target value, with a lower RAM consumption compared to a **Persistence** mode where all values are stored.

The Peer node always transfer the whole set of data it owns, so you can access multiple times the values from different slot in a node before use the ```LastIn_ClearData(nodeid)``` that frees the space.

The following are available for **LastIn**

```C
LastIn_IsData(nodeid);
LastIn_GetData(nodeid, nodeslot);
LastIn_GetAnalog(nodeid, nodeslot);
```