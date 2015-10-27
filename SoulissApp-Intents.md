# Intents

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

## Intent Structure

TODO