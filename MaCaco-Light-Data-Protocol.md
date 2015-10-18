# Introduction

MaCaco is a *binary* **event based** data protocol designed for microcontrollers with few bytes of RAM, it define the data structure and the protocol to exchange the data. It has a peer-to-peer structure and shall be transported over a peer-to-peer layer, however it can be used a master/slave protocol at the application level. MaCaco is almost a stateless protocol, means that while receiving a frame, it will include all the information to parse it and execute (if any) an action, is not required to store the history of the previous interaction.

In Souliss MaCaco frames are transported over [vNet](vNet Details) using 0x17 as vNet port.

## Data Structure

The Data Structure is an arrangement of the information defined into the node and exchanged with the MaCaco protocol, it drives the communication between different nodes and user interfaces. A value into a Data Structure assumes a different meaning depending on its position in the structure, giving a common interpretation to all other devices that has access to that data.

A detail description of the data structure is available [here](Data Structure).

## Frame Structure

The MaCaco protocol need transportation protocol ([vNet](vNet Details) in case of Souliss, but any other is applicable) and so hasn't either an addressing or a port assignment, each frame has a fixed header and a variable payload. Partially the structure of MaCaco is similar to Modbus, but include modification to support peer-to-peer and event based interaction between nodes.

The header of a MaCaco frame has 5 bytes length grouped as follow, due its peer-to-peer nature there is no difference between the header of a request and an answer. 

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**|
| :---: | :---: | :---: | :---: |

The  **Functional  Code**  is  an  identification  code,  while  parsing  the  frame  give information on what have to be done, example of functional codes are : Read request,  Read  answer, Ping  request, Ping  answer, Subscription request, Subscription answer. 

The **Put-in** is an identification code for the frame it-self, the node that starts the communication shall fill in that code and the answer will just echo that value. When receiving an incoming frame, the Put is used to link the received frame to the original request  issued.  Each  device  can  define  the  Put-in  independently.

The **Start Offset** is the first slot of the [data area](Data Structure) of the node that will receive the request, is used to identify data to read or write on the node, the number of data is specified with **Number Of**. A request frame is the header itself, an answer is the header plus a payload that contains an amount of data equal to **Number Of**. 

Due to it peer-to-peer nature, each node could handle both answer and request, mostly of functional codes are paired and there is an hex relationship between paired answer and request functional codes. As example, pair (Read request, Read answer) is (0x01, 0x11).

## Communication Data Flow

Potentially any node can start a communication, MaCaco is connection-less and each iteration is build of just two messages : the answer and the request. There is no acknowledge and consistency check, those are assumed to be carried by the transportation layer. 

There are three types of data flow in MaCaco : **Polling, Pushing and Subscribing**. In **polling mode** a node start a communication with a request, then it will receive the answer once. In **pushing mode** a node start a communication with a force request, and will not receive any answer. In **subscribing mode** a node start a communication with a subscribe request, that notify the interest in some data, after a request an answer follow immediately and later every time that an event occur on the subscribed node a new frame is sent automatically without any new request.

The subscribing reduce the channel usage, data are transmitted only if necessary and this free resources on nodes. At same time the subscriber may result in long time without any data, so is not know if the subscribed node is still healthy, since subscription are run-time and stored in RAM a reset of a subscribed node result in a broken subscription.

For this reason the subscriber node shall care of periodically renew of it subscriptions, there are no restriction on type of renew method to be used and each subscriber can use its own. The suggested mode is an adaptive polling, for each subscription is defined an healthy value that start from a predefined value, lower is the healthy greater is the polling rate and lower is the timeout time.
This technique allow an hybrid data flow, at very begin is similar to a polling and if answers are received in time then the time-out is increased, for an healthy node the polling rate is low to hours. In case of dirty communication channel, the healthy value goes to a middle value that result in a greater rate that helps to recover missed frames due to channel errors.

# Functional Codes and Frames

In MaCaco there are several way to transfer data, these are represented by relevant Functional Codes, as described in previous chapter all frames has the same structure but each field could have a different use based on the relevant functional code. The parsing of a MaCaco frame is unique and independent of the functional code, while the processing is functional code relevant.

There are two groups of functional codes, the first set is used for communication node to node and the other for user interface to [gateway](Gateway). The first set refers *Start Offset* and *Number Of* directly for the [data structure](Data Structure) of the target node, rather the other set refers to the whole network.

## Functional Codes for Node to Node Communication

In this paragraph are listed all functional codes that can be used for the communication between two MaCaco compliant nodes, functional codes are paired as per request and answer.

### Read digital and analog values

In reading mode the only data type accepted is the byte, so is not possible to receive only some bits from a node. Read request for digital values is addressed per byte.

Functional Codes : 

* 0x01 // Read request for digital values
* 0x11 // Read answer for digital values
* 0x02 // Read request for analog values
* 0x12 // Read answer for analog values

The most significant four bits of the functional code bytes are (if applicable) paired with a increased digit, all even digit in the most significant four bits of the functional code are used for request functional code, rather odds are for answers.
A request for three bytes starting from the first (0), with Put in identification 0xABCD looks like,

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**|
| :---: | :---: | :---: | :---: |
| 0x01 | 0xABCD | 0x00 | 0x03 |
The byte referred in *Start Offset* is the first in the *OUTPUT side* of the [data structure](Data Structure) (also referred as memory map in Souliss).
The answer has the same header with the paired functional code and the requested data, in the example the data are *0x0A, 0xA0, 0xAA*.

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**||
| :---: | :---: | :---: | :---: | :---: |
| 0x11 | 0xABCD | 0x00 | 0x03| 
| **Payload (byte 0)** | **Payload (byte 1)** | **Payload (byte 2)** | **Payload (byte 3)** | **Payload (byte 4)**| 
|0x0A | 0xA0 | 0xAA| - | - |

### Subscription

The subscription is used to get data when events (data change) occur in the source of data, rather the previous functional code are time based and data are received for every request. The structure of the frame is the same of previous functional codes.

Functional codes:

* 0x05 // Subscription request
* 0x15 // Subscription answer

Subscription request :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**|
| :---: | :---: | :---: | :---: |
| 0x05 | 0xABCD | 0x00 | 0x05 |

Subscription answer :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**||
| :---: | :---: | :---: | :---: | :---: |
| 0x15 | 0xABCD | 0x00 | 0x05| 
| **Payload (byte 0)** | **Payload (byte 1)** | **Payload (byte 2)** | **Payload (byte 3)** | **Payload (byte 4)**| 
|0x0A | 0xA0 | 0xAA| 0xA0 | 0xAA |

The answer is sent immediately after the request and at every change of the source data, in the Souliss implementation of MaCaco there is just one trigger for the whole data structure, so all subscribed are sent once if there is a data change also if this is not relevant the subscription. Is anyway possible use a trigger for each slot.
Subscription cannot be multiple, so a node cannot have two different subscription from the same subscriber node, the newest subscription always override the oldest.

### Force

Force functional codes are push methods, that impose a value into a register of a node there are four type of push. Forces has no answer and contains data, so are odds codes. This functional code write into the inputs of a node, so the Start Offset is relevant the INPUT of the [data structure](Data Structure) (also referred as memory map in Souliss).

Functional codes :

* 0x13 // Force back a register value
* 0x14 // Force register value
* 0x16 // Force register value (bit-wise AND)
* 0x17 // Force register value (bit-wise OR)

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**||
| :---: | :---: | :---: | :---: | :---: |
| 0x14 | 0x0000 | 0x00 | 0x05| 
| **Payload (byte 0)** | **Payload (byte 1)** | **Payload (byte 2)** | **Payload (byte 3)** | **Payload (byte 4)**| 
|0x01 | 0x10 | 0x11| 0x10 | 0x01 |

The functional code 0x16 and 0x17 allow only one byte in the payload, that byte is written using a bit-wise AND/OR boolean operation. 

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**||
| :---: | :---: | :---: | :---: | :---: |
| 0x16 or 0x17 | 0x0000 | 0x00 | 0x01| 
| **Payload (byte 0)** | **Payload (byte 1)** | **Payload (byte 2)** | **Payload (byte 3)** | **Payload (byte 4)**| 
|0x0A | - | - | - | - |

The value to force is 0x0A or 00001010b, if using 0x16 (bit-wise AND) assuming that current value in first input register is 01010101b the result is 00000000b, while a 0x17 (bit-wise OR) result is 01011111b and a 0x14 result is 00001010b.

The functional code 0x13 is a force back, it has the same structure of other forces but the node that receive a force back doesn't write in its data structure the values, but send a force equal to the one received. A force back can be used for watchdog.

### Ping

Ping is a basically network test functionality, can be used in run-time to identify if the communication with a node is properly working, it has no effect on the data structure (or memory map) and has no data. 

Functional codes :

* 0x08 // Ping request
* 0x18 // Ping answer

Ping request :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**|
| :---: | :---: | :---: | :---: |
| 0x08 | 0x0000 | 0x00 | 0x00| 

Ping answer :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**|
| :---: | :---: | :---: | :---: |
| 0x18 | 0x0000 | 0x00 | 0x00| 

### Error Codes

In case of not recognized functional codes, illegal address and data out of range or subscription refused (table full), the node reply with an error. The frame is an echo of the request with one of these functional codes:

* 0x83 // Functional code not supported
* 0x84 // Data out of range,
* 0x85 // Subscription refused

## Functional Codes for Gateway Communication

A [Gateway](Gateway) is a node is the middle of the communication between [User Interfaces](User Interfaces) and other nodes in the network, this is used to have a simpler communication. The user interface should not care for addressing and routing paths, it just refer nodes by an index (starting at 0) and collect all data available for that node.

The interaction with an user interface isn't peer-to-peer but use the classic client-server approach, the user interface is the client of the communication.
Starting from this point is assumed a [data structure](Data Structure) with 10 nodes each one composed of 8 slots (so 8+8+8 bytes to represent *TYPICALS*, *INPUTS* and *OUTPUTS*).

### State

The   state   is   a   subscription   of   data   from   a   gateway   node,   this   is   similar   to   the subscription request.

Functional Codes :

* 0x21 // Read state request with subscription
* 0x31 // Read state answer

Each user interface is allowed to perform only one subscription to the gateway, every new request override the previous one.

State Request :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**|
| :---: | :---: | :---: | :---: |
| 0x21 | 0xABCD | 0x00 | 0x01 |

Subscription answer :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**||
| :---: | :---: | :---: | :---: | :---: |
| 0x31 | 0xABCD | 0x00 | 0x08| 
| **Payload (byte 0)** | **Payload (byte 1)** | **Payload (byte 2)** | **Payload (byte 3)** | **Payload (byte 4)**| 
|0x0A | 0xA0 | 0xAA| 0xA0 | 0xAA |
| **Payload (byte 5)** | **Payload (byte 6)** | **Payload (byte 7)** | **Payload (byte 8)** | **Payload (byte 9)**| 
|0x0A | 0xA0 | 0xAA| - | - |

The **Number Of** values in the request is *0x01* and the number of bytes in the answer frame is *0x08*, this because in the communication with the gateway Start Offset and Number Of are no longer related to bytes but to nodes. The **Start Offset** is the first node to consider and the **Number Of** is the number of nodes to retrieve.

In the request of the example, is requested one node starting from the first one and the answer contains a number of bytes equal to the number of *SLOTS* multiplied by the number of requested nodes, in the example is assumed that a node contains slots for 8 bytes. In the answer Number Of is the number of bytes in the payload.

### Typicals

The   typical  is   a   polling  request  of   the   [Typicals](Typicals)   defined in the nodes, the user interface can request one or multiple node with a single frame and each node will provide its own data.

Functional Codes :

* 0x22 // Read typical logic request
* 0x32 // Read typical logic answer

Typicals Request :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**|
| :---: | :---: | :---: | :---: |
| 0x22 | 0xABCD | 0x00 | 0x02 |

Are requested two nodes, the answer contains will be split in two frames (coming directly from the relevant node) with 8 bytes in the payload containing the Typical values.

While parsing this frame shall be known the number of *SLOTS* (and so of bytes) received for each requested node. This information shall be retrieved by the user interface at first interaction before subscribing data.

Typicals Answer from Node 0 :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**||
| :---: | :---: | :---: | :---: | :---: |
| 0x32 | 0xABCD | 0x00 | 0x8| 
| **Payload (byte 0)** | **Payload (byte 1)** | **Payload (byte 2)** | **Payload (byte 3)** | **Payload (byte 4)**| 
|0x11 | 0x11 | 0x12| 0x12 | 0x21 |
| **Payload (byte 5)** | **Payload (byte 6)** | **Payload (byte 7)** | **Payload (byte 8)** | **Payload (byte 9)** |
|0x11 | 0x11 | 0x12| - | - |

Typicals Answer from Node 1 :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**||
| :---: | :---: | :---: | :---: | :---: |
| 0x32 | 0xABCD | 0x01 | 0x8| 
| **Payload (byte 0)** | **Payload (byte 1)** | **Payload (byte 2)** | **Payload (byte 3)** | **Payload (byte 4)**| 
|0x11 | 0x11 | 0x12| 0x12 | 0x21 |
| **Payload (byte 5)** | **Payload (byte 6)** | **Payload (byte 7)** | **Payload (byte 8)** | **Payload (byte 9)** |
|0x11 | 0x11 | 0x12| - | - |

### Force

The force request (0x33) is used to write values into the data structure of the node, only one node per time can be addressed, the Start Offset parameter is referred to the node that shall be addressed rather the Number Of is relevant the bytes involved in.

The payload of the message is written into the memory of the addressed node always starting from the first byte of its inputs.

Force Request :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**||
| :---: | :---: | :---: | :---: | :---: |
| 0x33 | 0xABCD | 0x03 | 0x08| 
| **Payload (byte 0)** | **Payload (byte 1)** | **Payload (byte 2)** | **Payload (byte 3)** | **Payload (byte 4)**| 
|0x00 | 0x01 | 0x00| 0x00 | 0x00 |
| **Payload (byte 5)** | **Payload (byte 6)** | **Payload (byte 7)** | **Payload (byte 8)** | **Payload (byte 9)**| 
|0x00 | 0x00 | 0x00| - | - |

In the example the second byte for node number three is forced to one, all the others are at zero (that is usually referred as neutral command).

An additional functional code (0x34) is used to force values based on the assigned *TYPICALS*, the payload can be forced in all inputs slots that are assigned to the typical number specified in the **Start Offset** of the request.
As example, forcing all typicals 21 (0x15) to value 0x04 result in this Force by Typical 

Request :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**||
| :---: | :---: | :---: | :---: | :---: |
| 0x33 | 0xABCD | 0x15 | 0x01| 
| **Payload (byte 0)** | **Payload (byte 1)** | **Payload (byte 2)** | **Payload (byte 3)** | **Payload (byte 4)**| 
|0x04 | - | -| - | - |

The force functional code of the buffered mode are not designed for node-to-node interaction, but can be used as same because nodes can be able to parse these functional codes also if are not gateways (depend on configuration). 

So is possible to force all values related to a typical with a single frame and without known the **TYPILCAS** in a node.


### Healthy

The healthy functional code lets retrieve the healthy values for the nodes that are gathered into the gateway. The gateway shall build a subscription channel for each node that needs to be collected, so for each node there is an healthy parameters defining the quality of the communication and rate of polling for the subscription.

For each node there is a unique healthy values sized for one byte, so for this functional code bytes and nodes has the same meaning and data size.

Functional Codes:

* 0x25 // Nodes healthy request
* 0x35 // Nodes healthy answer

Healthy Request :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**|
| :---: | :---: | :---: | :---: |
| 0x25 | 0xABCD | 0x00 | 0x0A |

Healthy Answer :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**||
| :---: | :---: | :---: | :---: | :---: |
| 0x35 | 0xABCD | 0x00 | 0x0A| 
| **Payload (byte 0)** | **Payload (byte 1)** | **Payload (byte 2)** | **Payload (byte 3)** | **Payload (byte 4)**| 
|0xFF | 0xFE | 0xF0| 0xFA | 0xF3 |
| **Payload (byte 5)** | **Payload (byte 6)** | **Payload (byte 7)** | **Payload (byte 8)** | **Payload (byte 9)**| 
|0xFF | 0xFE | 0xF0| 0xFA | 0xF3 |

These values can be used in the user interface for displaying the communication performances or to ignore data from channel with low healthy (because that data could be old or wrong).

### Database Structure

As discussed at begin of this chapter, the user interface need to know the sizing of the data structure of the nodes contained into the gateway, these information are used to size the internal database of the user interface and are also used for proper parsing of functional codes related to buffered mode.

Functional Codes :

* 0x26 // Database structure request
* 0x36 // Database structure answer

The answer has a fixed structure and contains the number of nodes configured in the gateway, the maximum number of allowed nodes, the number of slots for each node and the number of maximum subscription allowed by the gateway.

Database Structure Request :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**|
| :---: | :---: | :---: | :---: |
| 0x26 | 0xABCD | any | any |

Database Structure Answer : 

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**||
| :---: | :---: | :---: | :---: | :---: |
| 0x36 | 0xABCD | 0x00 | 0x04| 
| **Payload (byte 0)** | **Payload (byte 1)** | **Payload (byte 2)** | **Payload (byte 3)** | **Payload (byte 4)**| 
|0x05 | 0x0A | 0x08 | 0x05 | - |

This functional code shall be used to size in run-time the database of the user interface, and together with the ping functional code gives the basic communication before the subscribing. 

### Data

The   data   functional   code   has   same   structure   of   State   one   but   doesn't   build   a subscription, basically the user interface shall subscribe the nodes of its interest and periodically renew that subscription. Every time that the subscription is renewed the nodes answer with the full state and later with an answer for each data change.

Some times the user interface may require only partial data, not the whole database, also if there is no data change at the node. These data cannot be requested via State because it will override the previous subscription with a smallest one, in that cases the Data functional code can be used.

The use of Data request from the user interface automatically trigger the subscription of the Gateway to the nodes in the network.

Data Request :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**|
| :---: | :---: | :---: | :---: |
| 0x27 | 0xABCD | 0x00 | 0x01 |

Data Answer :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**||
| :---: | :---: | :---: | :---: | :---: |
| 0x37 | 0xABCD | 0x00 | 0x08| 
| **Payload (byte 0)** | **Payload (byte 1)** | **Payload (byte 2)** | **Payload (byte 3)** | **Payload (byte 4)**| 
|0x0A | 0xA0 | 0xAA| 0xA0 | 0xAA |
| **Payload (byte 5)** | **Payload (byte 6)** | **Payload (byte 7)** | **Payload (byte 8)** | **Payload (byte 9)**| 
|0x0A | 0xA0 | 0xAA| 0xA0 | 0xAA |

### Discover a Gateway node

This functional code is broadcasted by an user interface to get the IP address of the Gateway in the network.

Funcitonal Codes :

* 0x28  // Discover a gateway node request (broadcast) 
* 0x38  // Discover a gateway node answer (broadcast)

Discover a Gateway:

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**|
| :---: | :---: | :---: | :---: |
| 0x28 | 0x0000 | 0x00 | 0x00 |

Answer from the Gateway:

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**||
| :---: | :---: | :---: | :---: | :---: |
| 0x38 | 0x0000 | 0x00 | 0x04| 
| **Payload (byte 0)** | **Payload (byte 1)** | **Payload (byte 2)** | **Payload (byte 3)** | **Payload (byte 4)**| |0xC0 | 0xA8 | 0x01 | 0x11 | - |


## Dynamic Network Configuration

In the MaCaco protocol a set of functional codes dedicated to the dynamic configuration of the network are included, these are used only in case of [dynamic configuration](Addressing).

## Dynamic Subnet and Address

Nodes that hasn't a static address hard-coded can request a free address to the Gateway or SuperNodes, the process is in two step and the node should request first a subnet and then an address in the assigned subnet

Functional codes:

* 0x29 // Dynamic addressing request (broadcast)
* 0x39 // Dynamic addressing answer (broadcast)
* 0x2A // Subnet request (broadcast)
* 0x3A // Subnet answer (broadcast)

Subnet request :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**|
| :---: | :---: | :---: | :---: |
| 0x2A | 0xABCD | 0x02 | 0x00 |

In this case the **Put in** is used as identifier of the request, if multiple nodes are requesting an address they should use different identifiers. The **Start Offset** refer the [media number](Supported Network Architectures) for the requested address

Subnet answer :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**||
| :---: | :---: | :---: | :---: | :---: |
| 0x3A | 0xABCD | 0x00 | 0x02| 
| **Payload (byte 0)** | **Payload (byte 1)** | **Payload (byte 2)** | **Payload (byte 3)** | **Payload (byte 4)**| |0x00 | 0x65 | - | - | - |

The answer contains the subnet (0x6500)in little endian format. The request and the answer are both non-rebroadcastable, so will not span in the network and will only reach the first available SuperNode.

Address request :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**|
| :---: | :---: | :---: | :---: |
| 0x29 | 0xABCD | 0x02 | 0x65 |

The address request contains the received subnet (0x65) and is sent as broadcast because only the Gateway answer to address request. The subnet is always assumed 0xFF00.

Address answer : 

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**||
| :---: | :---: | :---: | :---: | :---: |
| 0x39 | 0xABCD | 0x00 | 0x02| 
| **Payload (byte 0)** | **Payload (byte 1)** | **Payload (byte 2)** | **Payload (byte 3)** | **Payload (byte 4)**| |0x02 | 0x65 | - | - | - |


## Join a network

A node can declare itself in the network and so be associated to the gateway, this is done with a broadcast frame.

Functional codes :

* 0x2B // Join a network gateway (broadcast)
* 0x2C // Join a network gateway and request a subscription reset (broadcast)

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**|
| :---: | :---: | :---: | :---: |
| 0x2B or 0x2C | 0x0000 | 0x00 | 0x00 |

The address from the underlying transportation layer is used (is not included in the frame) to add it into the nodes that compose the network, is a reset of subscription is requested, the gateway will subscribe back all nodes in the network.

### Set IP Address and WiFi Parameters

The Gateway (or Peers) that use IP as communication media can have the address set statically at runtime, together with other parameters, like the WiFi SSID and password.

Funcitonal codes:

* 0x2D  // Set IP Address, Subnet Mask and IP Gateway, define the node as Gateway/Peer for the network.
* 0x2E  // Set the WiFi SSID 
* 0x2F  // Set the WiFi Password 

Set IP Address and Gateway mode :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**| |
| :---: | :---: | :---: | :---: | :---: |
| 0x2D | 0x0000 | 0x01 | 0x0C| 
| **Payload (byte 0)** | **Payload (byte 1)** | **Payload (byte 2)** | **Payload (byte 3)** | **Payload (byte 4)**| 
|0xC0 | 0xA8 | 0x01| 0x11 | 0xFF |
| **Payload (byte 5)** | **Payload (byte 6)** | **Payload (byte 7)** | **Payload (byte 8)** | **Payload (byte 9)**| 
|0xFF | 0xFF | 0x00| 0xC0 | 0xA8 |
| **Payload (byte 10)** | **Payload (byte 11)** | **Payload (byte 12)** | **Payload (byte 13)** | **Payload (byte 14)**| 
|0x01 | 0x01 | - | - | - |

This example set the node as 192.168.1.17 as IP address with 255.255.255.0 subnet mask and 192.168.1.1 as IP Gateway (your router), the node will be also a Gateway for the Souliss network because **Start Offset** is set as 1, following are the available options:

| **Mode** | **Start Offset Value** |
|:---:|:---:|
| Peer with Static IP Address | 0x01 |
| Peer with DHCP IP Address | 0x04 |
| Gateway with DHCP IP Address | 0x02 |
| Gateway with Static IP Address | 0x03 |

Set the WiFi SSID :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**||
| :---: | :---: | :---: | :---: | :---: |
| 0x2E | 0x0000 | 0x00 | 0x07| 
| **Payload (byte 0)** | **Payload (byte 1)** | **Payload (byte 2)** | **Payload (byte 3)** | **Payload (byte 4)**| 
|0x73 | 0x6F | 0x75 | 0x6C | 0x69 |
| **Payload (byte 5)** | **Payload (byte 6)** | **Payload (byte 7)** | **Payload (byte 8)** | **Payload (byte 9)**| 
|0x69 | 0x73 | 0x73 | - | - |

This example set the WiFi SSID as "souliss"

Set the WiFi Password :

| **Functional Code (1 byte)** | **Put in (2 bytes)** | **Start Offset (1 byte)** | **Number Of (1 byte)**||
| :---: | :---: | :---: | :---: | :---: |
| 0x2F | 0x0000 | 0x00 | 0x07| 
| **Payload (byte 0)** | **Payload (byte 1)** | **Payload (byte 2)** | **Payload (byte 3)** | **Payload (byte 4)**| 
|0x73 | 0x6F | 0x75 | 0x6C | 0x69 |
| **Payload (byte 5)** | **Payload (byte 6)** | **Payload (byte 7)** | **Payload (byte 8)** | **Payload (byte 9)**| 
|0x69 | 0x73 | 0x73 | - | - |

This example set the WiFi Password as "souliss"