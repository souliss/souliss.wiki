**WORK IN PROGRESS**

A detailed Wireshark capture of the communication between the [user interfaces](User Interfaces) and the [Gateway](Gateway) is described below, the goal is help people interested in the development of new user interfaces for Souliss with a simplified guide.

You can found a complete description of the protocols used in Souliss in these two pages:

* [MaCaco Lightweight Protocol](MaCaco Light-Data Protocol)
* [vNet Transportation Protocol](vNet Details)

The **Wireshark file capture** can be *downloaded* at [this](https://github.com/souliss/wiki-images/blob/master/soulissapp_gateway_comm/SoulissApp%20vs%20Gateway.pcapng?raw=true) link. Please note that this doesn't cover the communication between nodes.

## Capture Analysis

### Ping

The *Ping* is a communication check that can be used to verify the functionality of the communication channel, this shall not be confused with the ICMP Ping, because is relevant the *MaCaco* protocol.

![](https://github.com/souliss/wiki-images/blob/master/soulissapp_gateway_comm/Ping.png?raw=true)

The capture shows the complete frame that is build as a MaCaco frame transported over vNet that in case of communication between an user interface and the Gateway is then encapsulated into an UDP frame. The Gateway is listening on UDP port 230, in the example the user interface send and then listed on port 23000 but any port can be used for the scope.

The string highlighted in blue is the vNet frame with MaCaco as payload, the first two bytes are the lengths of the whole frame, those are two because the packed is stripped two times. In this example the first value is *0x0C* that once stripped gives a frame of *0x0B* bytes.

The *0x17* is the vNet port used to transport MaCaco and is actually the only one used in the MaCaco implementation, following two bytes are the addresses of the vNet transportation: *0x0058* is the destination vNet address and the *0x43A2* is the source vNet address.

From the addressing point of view, the source vNet address is in this case the address of the user interface and the destination is the address of the Gateway node. Details on the vNet addressing are available in the [Addressing](Addressing) wiki page.

Starting from this point, the other bytes are MaCaco ones, the first byte is the functional code *0x08* that is the ping one. All functional codes and relevant frame structure are described in the [MaCaco](MaCaco Light-Data Protocol) wiki page.

Note that all the other frames are different only for the MaCaco frame, because the transportation is always IP based for this type of communication.

### Healthy 

![](https://github.com/souliss/wiki-images/blob/master/soulissapp_gateway_comm/Healthy.png?raw=true)

### Database Structure

![](https://github.com/souliss/wiki-images/blob/master/soulissapp_gateway_comm/Database%20Structure.png?raw=true)

### Typical Request

![](https://github.com/souliss/wiki-images/blob/master/soulissapp_gateway_comm/Typicals.png?raw=true)

### State Request (Subscription)

![](https://github.com/souliss/wiki-images/blob/master/soulissapp_gateway_comm/State.png?raw=true)

### Data Poll

![](https://github.com/souliss/wiki-images/blob/master/soulissapp_gateway_comm/Data%20Poll.png?raw=true)

### Force 

![](https://github.com/souliss/wiki-images/blob/master/soulissapp_gateway_comm/Force.png?raw=true)

### Notification after Subscription

![](https://github.com/souliss/wiki-images/blob/master/soulissapp_gateway_comm/Subscribed%20data.png?raw=true)