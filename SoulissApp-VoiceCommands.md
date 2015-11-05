## Voice Commands

From version 1.5.4 you can use your voice to issue commands to Souliss, using phone's language settings. After having enabled the relevant option (in *Services* menu), tap on the mic icon and use one of the following:

*  ` [<turn on>|<turn off>|<open>|<close>] [deviceName+] [nodeName]`
*  ` [sceneName]`

You should talk in the same language of your android device, using <all> keyword to activate multiple commands. 
The ```[deviceName+]``` means that multiple can be enumerated within a single voice command, the same output command will be sent to each one of them. Renaming devices is suggested in order to ease the recognition process. 

To read updated commands in your language, look for _strings_voicecommands.xml_ inside SoulissApp repository:

* [English](https://github.com/souliss/soulissapp/blob/master/soulissLib/src/main/res/values/strings_voicecommands.xml)

* [German](https://github.com/souliss/soulissapp/blob/master/soulissLib/src/main/res/values-de/strings_voicecommands.xml)

* [Spanish](https://github.com/souliss/soulissapp/blob/master/soulissLib/src/main/res/values-es/strings_voicecommands.xml)

* [Italian](https://github.com/souliss/soulissapp/blob/master/soulissLib/src/main/res/values-it/strings_voicecommands.xml)

* [Dutch - TODO](https://github.com/souliss/soulissapp/blob/master/soulissLib/src/main/res/values-nl/strings_voicecommands.xml)

* [Polish](https://github.com/souliss/soulissapp/blob/master/soulissLib/src/main/res/values-pl/strings_voicecommands.xml)

* [Portoguese](https://github.com/souliss/soulissapp/blob/master/soulissLib/src/main/res/values-pt/strings_voicecommands.xml)

* [Russian](https://github.com/souliss/soulissapp/blob/master/soulissLib/src/main/res/values-ru/strings_voicecommands.xml)

A Widget is available to send commands from the launcher screen, too. This feature is still experimental