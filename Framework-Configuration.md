# Framework Configuration

The framework configuration is just a collection of settings required to specify the architecture, transceiver and I/O module used in your node, in this way the proper code is automatically compiled and you can run the same sketch logic over different architectures.

The configuration is done through `#define` statements that are listed into the general configuration files. They are located inside `/conf` and `/bconf` folders, you can `#define` most of these setting into the sketch having the opportunity to bind sketch and relevant configuration together, this is called [**INSKETCH**](inSketch).

## An example configuration

It's easier to see how a sketch is configured than explaining it; consider the [e01_HelloWorld](https://github.com/souliss/souliss/blob/friariello/examples/ethernet/e01_HelloWorld/e01_HelloWorld.ino), this is configured to run over an Arduino Ethernet or Arduino UNO/Leonardo/Mega with Ethernet shield. The configuration looks like the followings:

```C
// Configure the framework
#include "bconf/StandardArduino.h"          // Use a standard Arduino
#include "conf/ethW5100.h"                  // Ethernet through Wiznet W5100
#include "conf/Gateway.h"                   // The main node is the Gateway, we have just one node
#include "conf/Webhook.h"                   // Enable DHCP and DNS

// Include framework code and libraries
#include <SPI.h>
#include "Souliss.h"
```

The `#include "bconf/StandardArduino.h"` specifies the board type (`bconf` stands for *board configuration*) as Standard Arduino with a Wiznet W5100 Ethernet Shield (or an embedded one, like in Arduino Ethernet) `#include "conf/ethW5100.h"` and configured as a [Gateway](Gateway).

The files **must be included before the `#include "Souliss.h"` statement, otherwise it will not have any effect**.

## List of available configuration files

The following files are located inside `/conf` folder and are used to specify a single piece or functionality required

| File Name | Description |
|-----|-----|
| DisableEEPROM.h | Disable configuration save on EEPROM |
| DynamicAddressing.h | Enable the dynamic addressing ([details](Addressing))|
| ethENC28J60.h | Use the Ethernet transceiver Microchip ENC28J60 |
| ethW5100.h | Use the Ethernet transceiver Wiznet W5100 |
| ethW5200.h | Use the Ethernet transceiver Wiznet W5200 |
| ethW5500.h | Use the Ethernet transceiver Wiznet W5500 |
| Gateway.h | Set the node as [Gateway](Gateway) |
| Gateway_wLastin.h | Set the node as [Gateway](Gateway) with Last In persistence | 
| Gateway_wPersistence.h | Set the node as [Gateway](Gateway) with full persistence | 
| HTTPinterface.h | Enable HTTP Interface | 
| IPBroadcast.h | Enable the IP Broadcast communication ([details](Addressing) |
| ModbusRTU.h | Enable Modbus RTU Interface |
| ModbusTCP.h | Enable Modbus TCP Interface |
| nRF24L01.h | Use the nRF24L01(+) 2.4 GHz radio |
| RuntimeGateway.h | Build a node that can switch between Gateway and Peer at runtime |
| Sleep.h | Enable the Sleep functionality for battery operated devices | 
| SmallNetwork.h | Reduce the network size and the relevant RAM usage (must be applied on all nodes) |
| SuperNode.h | Set the node as SuperNode |
| usart.h | Use the USART to communicate with other nodes (RS485 and wireless-usart) |
| usart_fast.h | Use the USART to communicate between two microcontrollers directly connected |
| UserinterfaceLockDown.h | Enable the User Inteface [Lockdown](Security) |
| WEBCONFinterface.h | Enable the WebConfig Interface |
| Webhook.h | Include DNS and DHCP, for Wiznet based devices |
| wifiMRF24.h | Use the Microchip MRF24 WiFi transceiver |
| WirelessExtender.h | Set the node as wireless extender |
| XMLinterface.h | Enable the XML Interfaface |

You should refer to the guide of each of these functionalities to fully understand when and how they can be used.

## List of available board configuration files

The following files are located inside `/bconf` folder and are used to specify a full board including all available functionalities.

| File Name | Description |
|---|---|
| Chibiduino_v1.h | Chibiduino, Arduino Duemilanove (compatible) with integrated 2.4 GHz radio |
| ControllinoMaxi.h | Controllino Maxi |
| ControllinoMaxi_EthernetBridge_RS485.h | Controllino Maxi, with Ethernet and RS485 |
| ControllinoMaxi_RS485.h | Controllino Maxi, RS485 only |
| DevDuino_v2.h | Arduino UNO (compatible) with nRF24L01 socket for battery operated nodes |
| DINo_v1.h | Arduino Duemilanove (compatible) with relay and Microchip ENC28J60 Ethernet transceiver |
| DINo_v1.h | Arduino Duemilanove (compatible) with relay and Microchip ENC28J60 Ethernet transceiver and RS485 |
| DINo_v2.h | Arduino Leonardo (compatible) with relay, Wiznet W5200 Ethernet transceiver |
| DINo_v2_EthernetBridge_RS485.h  | Arduino Leonardo (compatible) with relay, Wiznet W5200 Ethernet transceiver and RS485 |
| DINo_v2_RS485.h | Arduino Leonardo (compatible) with relay and RS485 |
| DINo_WiFi.h | ESP8266 Wroom WiFi with relay and optoinputs |
| DINo_WiFi_Bridge_RS485.h | ESP8266 Wroom WiFi with relay and optoinputs, with RS485 |
| DINo_WiFi_RS485.h | ESP8266 Wroom with relay and optoinputs, with RS485 and WiFi disabled |
| Industruino.h | Industruino  |
| Industruino_Ethernet.h | Industruino with Ethernet  |
| Industruino_EthernetBridge_RS485.h | Industruino with Ethernet and RS485 |
| IonoEthernet.h | IONO Shield with Arduino Ethernet |
| LYT8266_LEDBulb.h | Authometion LYT8266 WiFi Bulb |
| LYT88_LEDBulb_Radio.h | Authometion LYT88 Shield |
| MCU_ESP8266.h | Expressif ESP8266 WiFi SoC |
| Moteino.h | Arduino compatible with MRF69 900 MHz radio |
| OlimexAVRT32U4.h | Arduino Leonardo (compatible) with special pinout and UEXT |
| Olimex_ESP8266EVB | ESP8266 WiFi SoC Development Board |
| Olimexino328.h | Arduino Duemilanove (compatible) with special pinout and UEXT |
| Olimexino32U4.h | Arduino Leonardo (compatible) with special pinout and UEXT |
| OlimexMOD-ENC28J60.h | Microchip ENC28J60 Ethernet transceiver for UEXT |
| OlimexMOD-IO.h | I/O Board for UEXT |
| OlimexMOD-IO2.h | I/O Board for UEXT | 
| OlimexMOD-RGB.h | LED Board for UEXT |
| OlimexMOD-RS485.h | RS485 Board for UEXT |
| OlimexMOD-WIFI.h | Microchip MRF24 WiFi transceiver for UEXT |
| StandardArduino.h | Arduino board (Duemilanove, UNO, Leonardo or Mega) |
| XBoard.h | Arduino UNO (compatible) | 
| XBoardRelay.h | Arduino Ethernet (compatible) with relay |
