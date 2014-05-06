# Introduction
Briefly, Plugins are **NodeJS modules**, which can access most of bot's IRC events such as: *saying something to the channel, joining, and so on.* While building your plugin, you can use whole strength of NodeJS (additional modules, and what you want). If you are looking for events documentation, check _[no link yet, but [logger plugin](https://github.com/MrPoxipol/nibo/blob/master/plugins/logger.js) uses most of events]_.

# Setting up
Just create _yourpluginname.js_ file in plugins directory and add some mandatory settings (**exports** is highly required! If you forget about it, the variable/function cannot be visible for bot core):
``` js
exports.meta = {
	name: 'myplugin',
	description: 'Welcomes users, who joined to the channel'
};
```
# Handling events
We want to welcome users, who have joined to the channel, so we have to handle **onUserJoin** event:
``` js
exports.onUserJoin = function (bot, channel, user) {
    var message = util.format('Welcome %s to the channel %s!', user.nick, channel);
    bot.say(channel, message);
}
```
We have used **util** library, so we must to add (recomended on the top of the file):
```js
var util = require('util');
```
#### onBotJoin() arguments
* **bot** - the main bot (node-irc Client class)
* **channel** - channel on which the event occurred
* **user** - user info  array:
``` js
user = {
	nick: 'user-nick',
	username: '~username',
	host: 'user-host.net',
	fullName: 'user-nick!~username@user-host.net'
};
```
Check [node-irc API documentation](https://node-irc.readthedocs.org/en/latest/API.html#client) for more _Client_ methods.

# Test your plugins
Just edit the [config file](https://github.com/MrPoxipol/nibo/wiki/Config-options) and add _yourplugin_ name to the **plugins** array, e.g:
``` js
"plugins": ["aplugin", "yournewplugin"]
```
Save file and launch Nibo. If someone will join, you will see:
``` irc
* MrPoxipol joined to the channel #foo
<nibo> Welcome MrPoxipol to the channel #foo!
```