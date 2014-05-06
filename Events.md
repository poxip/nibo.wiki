# How to handle event
Events can be simple handled by plugin using pattern:
``` js
exports.eventName = function(eventArgs) {}; 
``` 
# Events documentation
* [onPluginInit (bot)](#onPluginInit)
* [onBotJoin (bot, channel)](#onBotJoin)
* [onTopic (bot, channel, topic, nick)](#onTopic)
* [onUserJoin (bot, channel, user)](#onUserJoin)
* [onMessage (bot, channel, user, message)](#onMessage)
* [onCommand (bot, user, channel, command)](#onCommand)
* [onUserNickChange (bot, user, channels)](#onUserNickChange)
* [onUserPart (bot, channel, user, reason)](#onUserPart)
* [onUserQuit (bot, user, channels, reason)](#onUserQuit)
* [onUserKick (bot, nick, by, channel, reason)](#onUserKick)
* [onMode (bot, channel, by, mode, target)](#onMode)
* [onNotice (bot, channel, to, message)](#onNotice)
* [onBotSay (bot, channel, message)](#onBotSay)
* [onUpdate (bot)](#onUpdate)

### onPluginInit (bot)
