## ProDINo WiFi Wroom - Hardware Bugs

These minor hardware bugs applies only to DINo WiFi boards purchased before 30st October 2016, all production after that date has been fixed.

**Receiving RS485 Data**

To receive data on the RS485 interface an external jumper between the UEXT and the USART headers is required, this because the *U6* device (see below picture) hasn't a pull-up, so you need to force *FT_TXD* (pin 4 on the USART header) to HIGH (3.3VDC) so that *RS485_RX* data will go to the USART interface of the ESP8266.

![](https://raw.githubusercontent.com/souliss/wiki-images/master/kmpdinowifi/dino_rs485.png) 

The connection between the UEXT and USART headers is shown in blue in the below picture

> Use a removable wire and don't keep this connection while programming the board with the USB to USART converter.

![](https://raw.githubusercontent.com/souliss/wiki-images/master/kmpdinowifi/dino_wifi_3.jpg)

**Opto-isolated inputs**

The opto-isolated inputs accept from 3VDC to 30VDC, the polarity shown in the label is wrong and need a reverse. On the terminal strip the first pin is the (+) and is followed by the (-) rather the label shows the opposite.

![](https://raw.githubusercontent.com/souliss/wiki-images/master/kmpdinowifi/dino_wifi_4.jpg)