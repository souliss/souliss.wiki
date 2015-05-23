# Supported Boards

Souliss runs over [multiple microcontrollers and network transceivers](Supported Hardware), those are used in Arduino and compatible boards like the one listed below. Boards that are not listed may also be compatible using a proper configuration.

## KMP Electronics DINo II / ProDINo

This is complete board, it include:

  * ATmega32U4 (as Arduino Leonardo) microcontroller
  * Wiznet W5200 Ethernet IP Transceiver
  * RS485 Transceiver
  * Four relays at 250V / 10A
  * Four opto-isolated inputs 4-24V
  * Onboard switching regulator, 9-30 VDC input supply

A previous release has been produced by KMTronics, it has worst power supply regulator circuit and is based on Microchip ENC28J60 and so bigger RAM usage.

This board has been largely used in Souliss installation, can be used in network mixed with Ethernet and RS485 connections and can drive directly small AC electrical loads.

## Freaklabs Chibiduino

Runs over an Atmel ATmega328P in 8 MHz configuration and has an Atmel AT86RF230 wireless transceiver, you can use its I/O pins to link objects.
You can bridge it to Ethernet using a shield with Wiznet W5100/W5200/W5500 or a Microchip ENC28J60.

### Arduino Boards

Runs over Atmel ATmega328P and ATmega32U4 is 16 MHz configuration, you can add any of the supported transceiver and use its I/O pins to link objects.

Mostly the following transceiver are used: W5100 and ENC28J60 for Ethernet, nRF24L01 for wireless transmission and any RS485 through USART for bus communication.

### Olimex Boards

Runs over Atmel ATmega328P and ATmega32U4 is 16 MHz configuration and are directly compatible with the relevant Arduino Duemilanove and Leonardo, it can be expanded with transceiver and I/O boards using the UEXT connector, driver for the following are included:

* Olimex MOD-ENC28J60
* Olimex MOD-WIFI
* Olimex MOD-IO  
* Olimex MOD-IO2 
* Olimex MOD-RGB 

Refer to the wiki's [Olimex Support](Olimex Support) page for further details.

### AirQ Network Boards

These boards communicate over a 433 MHz channel using a closed-source protocol that can be accessed using the AirQ ShielD. The AirQ boards are seen as I/O peripherals over the board, using their library you can access inputs and outputs easily.

Test was performed for boards running the sNET stack in release 1, but new ones are expected to work fine.

AirQ boards has CE marks.