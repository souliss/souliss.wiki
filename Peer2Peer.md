# Peer 2 Peer Communication

The Souliss network is based on *peer-to-peer* communication using **event-based** protocol in order to have a very fast response time and a very low footprint. Once a network has been setup, while adding nodes in your architecture a communication channel is automatically build between the [Gateway](Gateway) and Peer nodes, this communication channels are generally used by the user interfaces like [SoulissApp](SoulissApp).

You can build user defined communication in order to execute logic across multiple nodes.

## User defined Publish / Subscribe

The user defined *publish / subscribe* is a *broadcast* or *multicast* communication, the node that publish  notify a **topic** to all the other in the network; nodes that subscribe the topic act based on an user sketch. The *publish / subscribe* is completely peer-to-peer and doesn't relay on any central node.

The following code is used to publish and subscribe the **Alarm** topic.

```C
// Sender
if(...)	publish(Alarm);
```

```C	
// Receiver
if(subscribe(Alarm))
{
   // If you are here is because the Alarm topic has been recognized
}
```

At your option you can carry a payload using

```C
// Sender
uint8_t mypayload[10];

if(...)	publishdata(Alarm, mypayload, 10);
```

```C	
// Receiver
uint8_t mypayload_len;
uint8_t mypayload[10];
if(subscribedata(Alarm, mypayload, &mypayload_len))
{
   // If you are here is because the Alarm topic has been recognized
   // in the mypayload you will found the data send from the publisher node
   // in the mypayload_len the length of the data.
}
```

You can send up to ```MaCaco_PAYLOAD``` bytes.

## Remote Input

The *remote input* is a peer-to-peer unicast communication, is used to force a logic into a remote node as it was an input locally connected

As is done for a standard input connection, specify the *SLOT* and the command to force,

```C
if(...) RemoteInput(addr, slot, command);
```

## Network usage

A special care in the user sketch should be used in order to avoid communication flood, as rule of thumb the number of frames per second should never be greater than 1 per second. Have always in mind that Souliss communication is *event-based* and all user code shall always publish or send commands on event basis.

So for example, if you connect *RemoteInput* or *publish* to a pushbutton, ensure that only on first press data are sent and avoid to send data for all long time while the button is press.