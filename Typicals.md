# Introduction #

In Souliss the logics that drive your lights, curtains, LED, and others are pre-configured into so called Typicals. A Typical is a logic with a predefined set of inputs and outputs and a know behavior, are used to standardize the user interface and have a configuration-less behavior.

Once an user interface is started it ask the list of Typicals, each node reply with a list of available ones in the current setup, so that the user interface knows for each node the available functionality. [SoulissApp](SoulissApp) collects the Typicals at time of building the database, after a list of all functionality are available for remote control.

The node has a [data structure](Data Structure) build in *SLOT* and each *TYPICAL* is associated to one or more *SLOT*. Once assigned the logic of the *TYPICAL* reads periodically from the input *SLOT* and write back in the relevant output.

![](https://raw.githubusercontent.com/souliss/wiki-images/master/datastructure/data_structure_2.png)

Each *TYPICAL* has a predefined set of acceptable input commands and relevant outputs, this allow an easy interaction.

## Group of Typicals ##

The Typicals are grouped in 5 collection

| Group name | Description |
|---|---|
| T1n | Contains all Typicals from T11 to T1F. Is used for Lights, Door and Gates |
| T2n | Contains all Typicals from T21 to T2F. Is used for motorized garage door and curtains |
| T3n | Contains all Typicals from T31 to T3F. Is used for temperature control |
| T4n | Contains all Typicals from T41 to T4F. Is used for anti-theft and anti-intrusion integration |
| T5n | Contains all Typicals from T51 to T5F. Is used for analog measurements |

### Lights, Doors and Gates (T1n) ###

| Name | Description | Number of *SLOT* |
|---|---|---|
| T11 | Typical 11 : ON/OFF Digital Output with Timer Option | 1 |
| T12 | Typical 12 : ON/OFF Digital Output with AUTO mode | 1 |
| T13 | Typical 13 : Digital Input Value | 1 |
| T14 | Typical 14 : Pulse Digital Output | 1 |
| T15 | Typical 15 : RGB Light | 4 |
| T16 | Typical 16 : RGB LED Strip | 4 |
| T18 | Typical 18 : ON/OFF Digital Output (Step Relay) | 1 |
| T19 | Typical 19 : Single Color LED Strip | 2 |
| T1A | Typical 1A : Digital Input Pass Through | 1 |

### Motorized Garage Door and Curtains (T2n) ###

| Name | Description | Number of *SLOT* |
|---|---|---|
| T21 | Typical 21 : Motorized devices with limit switches | 1 |
| T22 | Typical 22 : Motorized devices with limit switches and middle position | 1 |

### Temperature Control (T3n) ###

| Name | Description | Number of *SLOT* |
|---|---|---|
| T31 | Typical 31 : Temperature control with cooling and heating mode | 5 |
| T32 | Typical 32 : Air Conditioner | 2 |

### Anti-Theft and Anti-Intrusion Integration (T4n) ###

| Name | Description | Number of *SLOT* |
|---|---|---|
| T41 | Typical 41 : Anti-theft integration (Main) | 1 |
| T42 | Typical 42 : Anti-theft integration (Peer) | 1 |

### Analog Measurements (T5n) ###

| Name | Description | Number of *SLOT* |
|---|---|---|
| T51 | Typical 51 : Analog input, half-precision floating point | 2 |
| T52 | Typical 52 : Temperature measure (-20, +50) °C | 2 |
| T53 | Typical 53 : Humidity measure (0, 100) % | 2 |
| T54 | Typical 54 : Light Sensor (0, 40) kLux | 2 |
| T55 | Typical 55 : Voltage (0, 400) V | 2 |
| T56 | Typical 56 : Current (0, 25)  A | 2 |
| T57 | Typical 57 : Power (0, 6500)  W | 2 |
| T58 | Typical 58 : Pressure measure (0, 1500) hPa | 2 |

## Use of Typicals Logic ##

As per [Data Structure](Data Structure) each logics (*TYPICAL*) is associated to a slot (one or more than one) from where it gets the inputs value and set the output ones.

As general syntax is only required to specify the slot,

```C
Set_T16(slot)	
Logic_T16(slot)
```

The Logic_T16 when executed will read input data from the relevant input _slot_ number and will place the result on the relevant output _slot_ number.
Send a command to a logic on *SLOT* means write on the relevant input slot using the [SoulissAPI](SoulissAPI) like *DigIn*, *DigInHold* and others.

The user interface need to know the typical number and the relevant *SLOT* in order to have the list of available commands that can be send and the input *SLOT* where those have to be written.