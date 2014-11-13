# Introduction
Briefly, Plugins are **NodeJS modules**, which can access most of bot's IRC events such as: *saying something to the channel, joining, and so on.* While building your plugin, you can use all abilities of NodeJS (additional modules, and other stuff you want to). If you are looking for events documentation, check _[no link yet, but [logger plugin](https://github.com/MrPoxipol/nibo/blob/master/plugins/logger.js) uses most of events]_.

# Setting up
Just create _yourpluginname.js_ file in plugins directory and add some mandatory settings (**exports** keyword is highly required! If you forget about it, the variable/function won't be visible by bot core):
``` js
exports.meta = {
	name: 'myplugin',
	description: 'Welcomes users, who joined to the channel'
};
```
# Handling events
To welcome users, who have joined to the channel, you have to handle **onUserJoin** event:
``` js
exports.onUserJoin = function (bot, channel, user) {
    var message = util.format('Welcome %s to the channel %s!', user.nick, channel);
    bot.say(channel, message);
}
```
You also need to include util library (preferably at the beggining of the file):
```js
var util = require('util');
```
#### onUserJoin() arguments
* **bot** - the main bot (node-irc Client class)
* **channel** - the channel on which the event occurred
* **user** - user info  array:
``` js
user = {
	nick: 'nickname',
	username: '~username',
	host: 'user-host.net',
	fullName: 'nickname!~username@user-host.net'
};
```
Check [node-irc API documentation](https://node-irc.readthedocs.org/en/latest/API.html#client) for more _Client_ methods.

# Testing your plugin
Just edit the [config file](https://github.com/MrPoxipol/nibo/wiki/Config-options) and add _yourplugin_ name to the **plugins** array, e.g:
``` js
"plugins": ["aplugin", "yournewplugin"]
```
Save file and launch the bot:
``` $ node nibo.js --config=config-file ```

When somebody joins, you will see something like this: 
``` irc
* MrPoxipol joined to the channel #foo
<nibo> Welcome MrPoxipol to the channel #foo!
```