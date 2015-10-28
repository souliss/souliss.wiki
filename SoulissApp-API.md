# Intents

**FEATURE ON THIS PAGE ARE UNDER DEVELOPMENT**

Intents are Android asynchronous messages which allow application components to request functionality from other Android components. Intents allow the interaction with components from the same applications as well as with components contributed by other applications.

## Interact with SoulissApp

The use of *Intents* allows external application to interact with SoulissApp, the intents share the same syntax of [Voice Commands](SoulissApp VoiceCommands), an external application can send a command via SoulissApp using,

*  ` [<turn on>|<turn off>|<open>|<close>] [deviceName+] [nodeName+]`
*  ` [sceneName]`

Read the actual state using,

*  ` [<get state>] [deviceName+] [nodeName+]`

Open SoulissApp and get directly into a list of devices using,

*  ` [<see node>] [nodeName+]`

It can be useful to force SoulissApp to get "connected" with the [Gateway](Gateway) using,

*  ` [<ping gateway>]`

You need to use the language settings of your smartphone, refer to [Voice Commands](SoulissApp VoiceCommands) for details.

## Automate Integration

The class `AutomateReceiver` extends `BroadcastReceiver`, so that [Automate](https://play.google.com/store/apps/details?id=com.llamalab.automate) users can use it and interact with SoulissApp.

![FlowChart](https://lh5.googleusercontent.com/-_ee7pkwjrPE/Vi_31nwvN5I/AAAAAAAAAis/KVVc95tG8js/w483-h859-no/unnamed.png)

## Broadcast Intent method

Use the **Send Broadcast** component under "APPS" blocks. Connect it in your custom flow, like on the example above.

![Automate Send Broadcast settings](https://lh5.googleusercontent.com/-oMAXgsJoC5Y/Vi_4A3Q0_1I/AAAAAAAAAi0/EpKMFGTs3ik/w483-h859-no/unnamed.png)

use "ACTION" field to specify desired command, using [voice commands](SoulissApp-VoiceCommands) syntax. Receiver class must be `it.angelic.receivers.AutomateReceiver`

## Tasker plug-in method

Another way of controlling SoulissApp via Automate app, is using Tasker compliant plugin. Since SoulissApp supports Tasker, too, this feature is also available. To use it, just choose "Plug-in action" block and select SoulissApp plugin. 

# Tasker Integration

> Tasker is an app which lets users perform actions based on conditions being met or events occuring. For example, the user may stipulate when an SMS arrives from my brother (event), and the day is Friday (condition), close the [garage door](https://github.com/souliss/souliss/blob/f36f411658460cb47db25c8faec4f4e11f39c5f5/examples/usart/e01_GarageDoor_n2/e01_GarageDoor_n2.ino) (action)


## Action Plugin

action plugins (also called a setting plugin) will extend the number of things that a user can cause Tasker to do e.g. to allow the user to execute a [scenario](SoulissApp#scenes)

![Tasker Action Plugin](https://lh6.googleusercontent.com/-6NLpPpHBNu8/Vi_70HVowlI/AAAAAAAA1gE/96QAofDJs0A/w500-h889-no/15%2B-%2B1)

This integration implements Tasker's [Action Plugin](http://tasker.dinglisch.net/plugins-intro.html). The plugin lets the user control soulissApp via String commands, pretty much like [voice commands](SoulissApp-VoiceCommands). Just select appropriate plugin and configure it providing desired command.

## Condition Plugins

Implementation is currently [being discussed](https://gitter.im/souliss/soulissapp-intents?source=orgpage)

## Event Plugins

Implementation is currently [being discussed](https://gitter.im/souliss/soulissapp-intents?source=orgpage)