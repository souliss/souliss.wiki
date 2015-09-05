The WebConfig is a HTTP based interface used to configure the Souliss nodes based on ESP8266 at run-time.

To enable the interface use ```#include "conf/WEBCONFinterface.h"```

## Application Programming Interface

You can run the WebConfig interface at any time using 

In the *setup()* start the webserver using

```C
 startWebServer();
```

In the *loop()* or any other cycle use

```C
 runWebServer();
```

## Configuration Example

The following code used in the *setup()* start the WebConfig only if there is no available IP configuration stored in the EEPROM or if the connection with the saved WiFi parameters fails. In that case the node runs the webserver only to offer a configuration interface.

```C
// Read the IP configuration from the EEPROM, if not available start
// the node as access point
if(!ReadIPConfiguration()) 
{	
   // Start the node as access point with a configuration WebServer
   SetAccessPoint();
   startWebServer();

   // We have nothing more than the WebServer for the configuration
   // to run, once configured the node will quit this.
   while(1)
   {
      yield();
      runWebServer(); 
   }
}
```

The ```SetAccessPoint()``` start the node as access point and DHCP server, access the WebConfig at address 192.168.4.1.