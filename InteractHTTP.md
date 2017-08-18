# Introduction 

An HTTP Interface is designed to allow any HTTP enabled device to send command via simple GET request, in most of the cases any application that is able to call an URL (webpage) is able to control the node via this interface.

Mostly this is used with application related to NFC tags or scheduler like Tasker. It use the same syntax of [HTTP/XML](XML-Interface) Interface and support only **/force** but has a lower RAM and FLASH consumption and runs on *all AVR based boards*.

## Configuration and Application Programming Interfaces (API)

To enable the HTTP Interface is enough to add ```#include "conf/HTTPInterface.h"``` within your configuration files, and use the following API

In the *setup()* init with
```C
Init_HTTPServer();
```


In the *loop()* into a *FAST* phase 
```C
Run_HTTPServer();
```