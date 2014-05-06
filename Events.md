# How to handle event
Events can be simple handled by plugin using pattern:
``` js
exports.eventName = function(eventArgs) {}; 
``` 
# Events documentation
* [onPluginInit (bot)](#onPluginInit (bot))
* [onBotJoin (bot, channel)](#onBotJoin (bot, channel))
* [onTopic (bot, channel, topic, nick)](#onTopic (bot, channel, topic, nick))
* [onUserJoin (bot, channel, user)](#onUserJoin (bot, channel, user))
* [onMessage (bot, channel, user, message)](#onMessage (bot, channel, user, message))
* [onCommand (bot, user, channel, command)](#onCommand (bot, user, channel, command))
* [onUserNickChange (bot, user, channels)](#onUserNickChange (bot, user, channels))
* [onUserPart (bot, channel, user, reason)](#onUserPart (bot, channel, user, reason))
* [onUserQuit (bot, user, channels, reason)](#onUserQuit (bot, user, channels, reason))
* [onUserKick (bot, nick, by, channel, reason)](#onUserKick (bot, nick, by, channel, reason))
* [onMode (bot, channel, by, mode, target)](#onMode (bot, channel, by, mode, target))
* [onNotice (bot, channel, to, message)](#onNotice (bot, channel, to, message))
* [onBotSay (bot, channel, message)](#onBotSay (bot, channel, message))
* [onUpdate (bot)](#onUpdate (bot))

### onPluginInit (bot)
