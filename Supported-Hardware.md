# Supported Hardware

Souliss is written in C++ and is partially based on the Arduino [cores](http://www.arduino.cc/en/Guide/Cores), its operational functionality are strictly related to the network transceiver and relevant drivers. The following list the microcontrollers that are actually supported in Souliss, for each of them there is a specific set of drivers and interfaces.

* Arduino AVR Boards with supported network transceiver
* Expressif ESP8266 WiFi (code running directly over ESP8266)

You can mix the following microntroller and transceiver to get a full network node running Souliss. The code has been written to compile with the Arduino IDE, ensure that cores relevant the microcontroller of your interest are included in your IDE.

## Arduino AVR-based Boards

As general rule, all the AVR ATmega microcontroller that has an Arduino core can run Souliss, restrictions apply on flash and RAM size, the following are supported in Souliss and has the relevant core installed in any Arduino IDE.

* Atmel AVR ATmega328P
* Atmel AVR ATmega32U4
* Atmel AVR ATmega2560

Drivers for listed **network transceiver** are provided in the framework 

* Atmel AT86RF230 (Wireless - 2.4 GHz IEEE 802.15.4)
* Nordic nRF24L01 and nRF24L01+ (via Hardware SPI or Software SPI)
* Wiznet W5100 (Ethernet)
* Wiznet W5200 (Ethernet)
* Wiznet W5500 (Ethernet)
* Atmel AVR USART
* Ciseco XRF 900 MHz Radio (through USART)
* Any differential RS485 transceiver (through USART)
* HopeRF RFM69HW (Wireless 800-900 MHz)

**Legacy Support**

The following transceiver are supported in Souliss but are not getting the latest features.

These Microchip transceiver doesn't include a TCP/IP stack and for this reason runs on *uIP TCP/IP*, this stack support only static IP configuration (doesn't include DHCP), for the same there is no provision of *Dynamic Addressing* features to assign at runtime the **vNet** addresses:
* Microchip ENC28J60 (Ethernet)
* Microchip MRF24WB0MA (WiFi) up to firmware release 0x120C

## Additional Atmel ATmega AVR Microcontroller

The following ATmega microcontroller are not included in the Arduino IDE and can be added manually:

* Atmel ATmega1280 (Moteino Core, [install instruction](https://github.com/LowPowerLab/Moteino/tree/master/MEGA/Core))

## Expressif ESP8266 based board

The ESP8266 is a SoC that include a microcontroller and a WiFi radio, board based on this IC doesn't need additional transceiver. 

* Expressif ESP8266 (ESP8266 Core, [install instruction](https://github.com/esp8266/Arduino))

Drivers for listed **network transceiver** are provided in the framework 

* ESP8266 embedded WiFi radio
* Any differential RS485 transceiver (through USART)

# Supported Cores

The following table list the supported core for Souliss, using a different core release may result in unstable behavior or compilation errors.

**Souliss v.7.0.6**

| Microcontroller | Core Release | Core Mantainers |
|:---:|:---:|:---:|
| Arduino AVR | 1.6.7 | [Arduino.cc](https://github.com/arduino) |
| Moteino AVR | - | [LowPower Lab](https://github.com/LowPowerLab/Moteino) |
| ESP8266 | 1.6.5-974-g39819F0 | [ESP8266 Team](https://github.com/esp8266/Arduino) |

**Souliss v.7.0.5**

| Microcontroller | Core Release | Core Mantainers |
|:---:|:---:|:---:|
| Arduino AVR | 1.6.5 | [Arduino.cc](https://github.com/arduino) |
| Moteino AVR | - | [LowPower Lab](https://github.com/LowPowerLab/Moteino) |
| ESP8266 | 1.6.5-974-g39819F0 | [ESP8266 Team](https://github.com/esp8266/Arduino) |

**Souliss v7.0.1 to v.7.0.3**

| Microcontroller | Core Release | Core Mantainers |
|:---:|:---:|:---:|
| Arduino AVR | 1.6.5 | [Arduino.cc](https://github.com/arduino) |
| Moteino AVR | - | [LowPower Lab](https://github.com/LowPowerLab/Moteino) |

The **Alpha 6** release of Souliss compiles under Arduino IDE 1.6.x, previous release compiles in 1.6.x and previous.