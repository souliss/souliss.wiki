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

This board has been largely used in Souliss installation, can be used in network mixed with Ethernet and RS485 connections and can drive directly small AC electrical loads.

**Previous KMTronic DINo**

A previous release has been produced by KMTronics, it has worst power supply regulator circuit and is based on Microchip ENC28J60 and so bigger RAM usage. This board is still supported in Souliss for Ethernet only (RS485 isn't supported) use.

## Freaklabs Chibiduino

The Chibiduino (v1) is a wireless prototyping Arduino compatible board, 

* Atmel ATmega328P in 8 MHz configuration
* Atmel AT86RF230 wireless transceiver (2.4 GHz)

You can bridge it to Ethernet using a shield with Wiznet W5100/W5200/W5500 or a Microchip ENC28J60. Refer to [transceiver connection and configuration details](Transceiver Connection) page for details on how wire the supported transceiver and how change the configuration option.

Actually multiple version of Chibiduino are available, the actual v2 at 2.4 GHz is compatible with the Souliss drivers, rather the 900 MHz radio transceiver has not been tested and may require minor modification to the code.

## Moteino RFM69HW

The Moteino are wireless board in a small shape, Souliss contains drivers only for RFM69HW radios (800-900 MHz), the following modules are supported:

* Moteino
* Moteino USB
* Moteino Mega

In order to use Moteino, you have to install the relevant [cores](https://github.com/LowPowerLab/Moteino/tree/master/MEGA/Core).

You can bridge it to Ethernet using a shield with Wiznet W5100/W5200/W5500 or a Microchip ENC28J60. Refer to [transceiver connection and configuration details](Transceiver Connection) page for details on how wire the supported transceiver and how change the configuration option.

## Arduino Boards

Most of the Arduino AVR based boards can be used with Souliss,

* Arduino Duemilanove,
* Arduino UNO,
* Arduino Leonardo,
* Arduino Mini,
* Arduino Micro,
* Arduino Mega 2560

Generally boards based on AVR microcontroller listed [here](Supported Hardware) can be used in Souliss, all [supported transceiver](Supported Hardware) can be used, the most used are:

* Wiznet W5100 (Official Ethernet Shield)
* Microchip ENC28J60 (Unofficial Ethernet Shield)
* Nordic nRF24L01 2.4 GHz radio
* Maxim RS485 Converter (through USART)

Refer to [transceiver connection and configuration details](Transceiver Connection) page for details on how wire the supported transceiver and how change the configuration option.

## Expressif ESP8266 based boards

A set of ESP8266 based boards is available from several manufacturer (the main is Expressif) and all can be used with Souliss running directly on the module, this is based on porting of Arduino cores for this SoC. The use of ESP8266 is supported for WiFi and USART-based communication.

Using a 3V3 RS485 transceiver connected to the USART the ESP8266 became a WiFi to RS485 bridge with full Souliss features.

## Olimex Boards

Olimex has several products based on AVRs with Arduino bootloader that can be used with Souliss as listed below,

* Olimexino-328  (Arduino Duemilanove compatible)
* Olimexino-32U4 (Arduino Leonardo compatible)
* AVR T-32U4         (Arduino Leonardo compatible)

Those board has UEXT connector and can be expanded with following modules,

* Olimex MOD-ENC28J60
* Olimex MOD-WIFI
* Olimex MOD-IO  
* Olimex MOD-IO2 
* Olimex MOD-RGB 

Refer to the wiki's [Olimex Support](Olimex Support) page for further details.

A set of products based on ESP8266 are also supported in Souliss, for those no support of UEXT extension is actually available.

* ESP8266-EVB
* MOD-WIFI-ESP8266-DEV

## AirQ Network Boards

These boards communicate over a 433 MHz channel using a closed-source protocol that can be accessed using the AirQ ShielD. The AirQ boards are seen as I/O peripherals over the board, using their library you can access inputs and outputs easily.

Test was performed for boards running the sNET stack in release 1, but new ones are expected to work fine.

AirQ boards has CE marks.