# Introduction #

Inside a distributed network like the Souliss one, it can be sometimes useful to be able to collect data into a single point. This is in contrast with the distributed architecture, but gives freedom for some application.

The Gateway is typically used only for the user interfaces that get all data without a prior knowledge of the network itself; the result is a distributed network for the execution of logics, but data collection is centralized and flowing from a single node to an user interface.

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
_increasedRAM_ = 2 * MaCaco_SLOT * MaCaco_NODES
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

# LastIn Mode #

The LastIn Mode is a functionality available on Gateway nodes that stores the last incoming data, then offers it for further processing via Interfaces. **It suits the needs of event-based** (rather than polling) **interfaces**. 

Using the LastIn Mode there is a lower RAM usage if compared to Persistance one

As rule of thumb the RAM usage growth can be calculated as
```C
_increasedRAM_ = 2 * MaCaco_NODES + 2 * MaCaco_SLOT * MaCaco_L_BUFSIZE
```

With default configuration the number of data frames stored (MaCaco_L_BUFSIZE) is 3.

(Nodes, Slot) | Increase in RAM
--- | ---
30, 35 | 330 bytes
45, 24 | 234 bytes
70, 4 | 164 bytes
8, 10 | 76 bytes