# Introduction

Nodes configuration can be completely defined at runtime using the *DynamicAddressing* and *RuntimeGateway* options, both use the EEPROM to store configuration data and preserve them across a node reboot.

## Runtime Gateway

A node defined as *Runtime Gateway* is able to change its behavior at runtime, this feature can be enabled using ```#include "conf/RuntimeGateway.h"``` instead of ```#include "conf/Gateway.h"```, all nodes are compiled as Runtime Gateway and at runtime only one is elected as Gateway.

```C
// Configure the Souliss framework
#include "conf/RuntimeGateway.h"            // This node is a Peer and can became a Gateway at runtime
#include "conf/DynamicAddressing.h"         // Use dynamically assigned addresses
#include "conf/IPBroadcast.h"               // Use IP Broadcast for Ethernet/WiFi nodes without a static address

#include "Souliss.h"

void setup()
{
    Initialize();
    
    ReadIPConfiguration();

    if (IsRuntimeGateway())
    {
        // Connect to the WiFi network and get an address from DHCP                      
        SetAsGateway(myvNet_dhcp);       // Set this node as gateway for SoulissApp  
        SetAddressingServer();
    }
    else 
    {
        // This board request an address to the gateway at runtime, no need
        // to configure any parameter here.
        SetDynamicAddressing();  
        GetAddress();
    }
    
    ...
    
}

void loop()
{  
    EXECUTEFAST() {                     
        UPDATEFAST();   
        
    ...
      
        // Run communication as Gateway or Peer
        if (IsRuntimeGateway())
            FAST_GatewayComms(); 
        else 
            FAST_PeerComms();   
    }

    EXECUTESLOW() {
        UPDATESLOW();

        SLOW_10s() {  // Read temperature and humidity from DHT every 110 seconds  
                Timer_DimmableLight(MYLED);   
        }
        
        // If running as Peer
        if (!IsRuntimeGateway())
            SLOW_PeerJoin();
    } 
}    
```

## Dynamic Addressing

In case of *Dynamic Addressing* the [Gateway](Gateway) node acts as addressing server, providing a subnet and an address to nodes. Values are then stored in the EEPROM and reused each time. This features works for all medias and can be mixed in network that has also nodes with static vNet address assigned, the addressing server must be an IP (Ethernet / WiFi) device.

To enable the dynamic addressing use ```#include "conf/DynamicAddressing.h"``` configuration option and ```#include "EEPROM.h"```, then on the [Gateway](Gateway) node use 

```C
SetAddressingServer();
``` 

the IP address can be Static, dynamic on DHCP or defined at runtime.

On the peer node that need to get an address:

```C
SetDynamicAddressing();
GetAddress();
```

As result the Gateway will looks like

```C
// Configure the framework
...

#include "conf/DynamicAddressing.h"         // Use dynamic addresses
#include "conf/IPBroadcast.h"               // Use IP Broadcast for Ethernet/WiFi nodes without a static address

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
    SetAddressingServer();

    // Optionally you can specify static addressing for nodes that has a
    // static address configured
    SetAsPeerNode(peer_address1, 1);
    SetAsPeerNode(peer_address2, 2);
    
    ...
}

```

On the Peer will looks like

```C
#include "conf/DynamicAddressing.h"         // Use dynamic address
#include "conf/IPBroadcast.h"               // This applies only for Ethernet/WiFi peers without a static or DHCP based IP address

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

The *Gateway* will keep the *Peer* address in the EEPROM and this makes the link persistent over reboot of the nodes, but a periodically broadcast of the Peer position allow the other nodes to build automatically their routing tables, as per below code:

```C
    EXECUTESLOW() { 
        UPDATESLOW();
         
        // Here we periodically check for a gateway to join
        SLOW_PeerJoin(); 
   }
```

## Dynamic Join

Is allowed the use of static assigned vNet address and **Dynamic Addressing**, in this case the *Peer* node will not require an address but will simply **join** the *Gateway*, the **EEPROM** is used only on the *Gateway* side to store the addresses of the Peer that has joined and preserve across reboots.

The *Gateway* shall be configured as per previous **Dynamic Addressing** example and should have static address, rather the *Peer*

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
    SetAddress(0xAB02, 0xFF00, 0xAB01);
}

void loop()
{
   EXECUTEFAST() {                     
        UPDATEFAST();   
        
         ...

         // Join the Gateway
         START_PeerJoin();
   }

    EXECUTESLOW() { 
        UPDATESLOW();
         
        // Here we periodically check for a gateway to join
        SLOW_PeerJoin(); 
   }
}
```

## Mandatory note, erase the EEPROM

It's mandatory to run the [erase](https://github.com/souliss/souliss/tree/friariello/examples/zeroconf/erase_ZeroConf) sketch at first, this ensure that the EEPROM is free from old data.