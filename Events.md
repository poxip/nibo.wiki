# How to handle event
Events can be simple handled by plugin using pattern:
``` js
exports.eventName = function(eventArgs) {}; 
``` 

# List of supported events
* [onPluginInit](#onPluginInit)
* [onBotJoin](#onBotJoin)
* [onTopic](#onTopic)
* [onUserJoin](#onUserJoin)
* [onMessage](#onMessage)
* [onCommand](#onCommand)
* [onUserNickChange](#onUserNickChange)
* [onUserPart](#onUserPart)
* [onUserQuit](#onUserQuit)
* [onUserKick](#onUserKick)
* [onMode](#onMode)
* [onNotice](#onNotice)
* [onBotSay](#onBotSay)
* [onUpdate](#onUpdate)
