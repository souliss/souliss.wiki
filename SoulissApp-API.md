# Intents

**FEATURE ON THIS PAGE ARE UNDER DEVELOPMENT**

Intents are Android asynchronous messages which allow application components to request functionality from other Android components. Intents allow the interaction with components from the same applications as well as with components contributed by other applications.

## Yet to be implemented

Read the actual state using,

*  ` [<get state>] [deviceName+] [nodeName+]`

Open SoulissApp and get directly into a list of devices using,

*  ` [<see node>] [nodeName+]`

You need to use the language settings of your smartphone, refer to [Voice Commands](SoulissApp VoiceCommands) for details.

# Automate Integration

The class `AutomateReceiver` extends `BroadcastReceiver`, so that [Automate](https://play.google.com/store/apps/details?id=com.llamalab.automate) users can use it and interact with SoulissApp.

![FlowChart](https://raw.githubusercontent.com/souliss/wiki-images/master/misc/Automate_SendBroadcast.jpg)

## Send Command - Broadcast Intent method

Use the **Send Broadcast** component under "APPS" blocks. Connect it in your custom flow, like on the example above.

![Automate Send Broadcast settings](https://raw.githubusercontent.com/souliss/wiki-images/master/misc/automate_send_broadcast.jpg)

Specify "PACKAGE it.angelic.soulissclient. Use "DATA URI" field to specify desired command, using [voice commands](SoulissApp-VoiceCommands) syntax. Receiver class must be `it.angelic.receivers.AutomateReceiver` (choose it from the list), while ACTION must be manually set to "it.angelic.soulissclient.SEND_COMMAND". Available commands, just to recall them, are:

*  ` [<turn on>|<turn off>|<open>|<close>] [deviceName+] [nodeName+]`
*  ` [sceneName]`
*  ` [PING]` (may be useful to force SoulissApp to get "connected" with the [Gateway](Gateway))

## Send Command - Tasker plug-in method

Another way of controlling SoulissApp via Automate app, is using Tasker compliant plugin. Since SoulissApp supports Tasker, too, this feature is also available. To use it, just choose "Plug-in action" block and select SoulissApp plugin. You can configure it exactly as it was a [Tasker Souliss plug-in](Action Plugin).

 
## Receive Broadcast Intent

SoulissApp may be 'overridden' with this receiver, that simply wraps [Macaco](MaCaco%20Light-Data%20Protocol) frames received from the UDP socket. Create a new Automate block, choosing the *Broadcast Receive* component.

![Automate Receive Broadcast flow](https://raw.githubusercontent.com/souliss/wiki-images/master/misc/automate_receive_intent.png)

Data is made available with action `it.angelic.soulissclient.RAW_MACACO_DATA`, the extras will contain raw Macaco datagrams. You could use "OUTPUT VARIABLES" to store received data, in order to make it available to the rest of the flow (the _fiber_)


# Tasker Integration

> Tasker is an app which lets users perform actions based on conditions being met or events occuring. For example, the user may stipulate when an SMS arrives from my brother (event), and the day is Friday (condition), close the [garage door](https://github.com/souliss/souliss/tree/friariello/examples/ethernet/e02_GarageDoor_n1) (action)


## Action Plugin

action plugins (also called a setting plugin) will extend the number of things that a user can cause Tasker to do e.g. to allow the user to execute a [scenario](SoulissApp#scenes)

![Tasker Action Plugin](https://raw.githubusercontent.com/souliss/wiki-images/master/misc/Tasker_Screenshot.jpg)

This integration implements Tasker's [Action Plugin](http://tasker.dinglisch.net/plugins-intro.html). The plugin lets the user control soulissApp via String commands, pretty much like [voice commands](SoulissApp-VoiceCommands). Just select appropriate plugin and configure it providing desired command.

## Condition Plugins

**Condition plugins** are designed to asynchronously reply to a user-specified query. The result value is a boolean, that specificates if the given condition is true. Query must contain the desired status value, to let souliss determine whether the condition is verified or not. For example, the query string "Dining Room light on" would be true if the specified device's output contains "on".

The Souliss condition plugin is available as a "Status Context" in the "Plugin" Tasker category; you can choose it and specify desired condition query.

Additionally, the query includes the following variables, that will be visible in any tasks that run as a result of a change in plugin state.
* %devicename - name of the matched device (if any)
* %numtipici - total number of devices in the accessed souliss network
* %devicestatus - actual status of the recognized device (if any)
