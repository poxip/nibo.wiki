# How to handle event
Events can be simple handled by plugin using pattern:
``` js
exports.eventName = function(eventArgs) {}; 
``` 
# Events documentation
* [onPluginInit (bot)](#onplugininit-bot))
* [onBotJoin (bot, channel)](#onbotjoin-bot,-channel))
* [onTopic (bot, channel, topic, nick)](#ontopic-bot,-channel,-topic,-nick))
* [onUserJoin (bot, channel, user)](#onuserjoin-bot,-channel,-user))
* [onMessage (bot, channel, user, message)](#onmessage-bot,-channel,-user,-message))
* [onCommand (bot, user, channel, command)](#oncommand-bot,-user,-channel,-command))
* [onUserNickChange (bot, user, channels)](#onusernickchange-bot,-user,-channels))
* [onUserPart (bot, channel, user, reason)](#onuserpart-bot,-channel,-user,-reason))
* [onUserQuit (bot, user, channels, reason)](#onuserquit-bot,-user,-channels,-reason))
* [onUserKick (bot, nick, by, channel, reason)](#onuserkick-bot,-nick,-by,-channel,-reason))
* [onMode (bot, channel, by, mode, target)](#onmode-bot,-channel,-by,-mode,-target))
* [onNotice (bot, channel, to, message)](#onnotice-bot,-channel,-to,-message))
* [onBotSay (bot, channel, message)](#onbotsay-bot,-channel,-message))
* [onUpdate (bot)](#onupdate-bot))

### onPluginInit (bot)
