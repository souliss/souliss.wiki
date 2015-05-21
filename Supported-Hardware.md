# Supported Hardware

Souliss is written in C++ and is partially based on the Arduino cores, its operational functionality are strictly related to the network transceiver and relevant drivers. The following list the microcontrollers that are actually supported in Souliss, for each of them there is a specific set of drivers and interfaces.

* Arduino AVR Boards with supported network transceiver
* Expressif ESP8266 WiFi (code running directly over ESP8266)

You can mix the following microntroller and transceiver to get a full network node running Souliss. The code has been written to compile with the Arduino IDE, ensure that cores relevant the microcontroller of your interest are included in your IDE.

## Arduino AVR-based Boards

As general rule, all the AVR ATmega microcontroller that has an Arduino core can run Souliss, restrictions apply on flash and RAM size, the following are supported:

* Atmel AVR ATmega328P
* Atmel AVR ATmega32U4
* Atmel AVR ATmega2560

Drivers for the listed network peripherals are provided in the framework and has full support

### Network Transceiver :
* Atmel AT86RF230 (Wireless - 2.4 GHz IEEE 802.15.4)
* Nordic nRF24L01 and nRF24L01+ (via Hardware SPI or Software SPI)
* Wiznet W5100 (Ethernet)
* Wiznet W5200 (Ethernet)
* Wiznet W5500 (Ethernet)
* Microchip ENC28J60 (Ethernet)
* Microchip MRF24WB0MA (WiFi) up to firmware release 0x120C
* Atmel AVR USART
* Ciseco XRF 900 MHz Radio (through USART)
* Maxim RS485 (through USART)
* HopeRF RFM69HW (Wireless 800-900 MHz)

## Expressif ESP8266 based board

The ESP8266 is a SoC that include a microcontroller and a WiFi radio, board based on this IC doesn't need additional transceiver. 