A detailed Wireshark capture of the communication between the [user interfaces](User Interfaces) and the [Gateway](Gateway] is described below, the goal is help people interested in the development of new user interfaces for Souliss with a simplified guide.

You can found a complete description of the protocols used in Souliss in these two pages:

* [MaCaco Lightweight Protocol](MaCaco Light-Data Protocol)
* [vNet Transportation Protocol](vNet Details)

The Wireshark capture file can be downloaded at [this](https://github.com/souliss/wiki-images/blob/master/soulissapp_gateway_comm/SoulissApp%20vs%20Gateway.pcapng?raw=true) link. Please note that this doesn't cover the communication between nodes.

## Capture Analysis

### Ping

![](https://github.com/souliss/wiki-images/blob/master/soulissapp_gateway_comm/Ping.png?raw=true)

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