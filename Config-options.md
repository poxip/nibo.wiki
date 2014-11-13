If you don't know how to use JSON, check [this simple tutorial](http://www.w3schools.com/json/).

An example of correct Nibo's config: [https://github.com/MrPoxipol/nibo/blob/master/config.json](https://github.com/MrPoxipol/nibo/blob/master/config.json)
# Available options
* **server:**
  * host: _string_, default: `'irc.freenode.net'`
  * port: _number_, default: `6667`
* **bot**
  * nick: _string_, default: `'nodejs-bot'`
  * userName: _string_, default: `'node'`
  * realName: _string_, default: `'Nibo JS Bot http://git.io/y5fYXQ'`
* channels: _string array_, default: `[]`
* commandPrefix: _string_, default: `'.'`
* joinOnInvite: _boolean_, default: `true // bot should join to the channel on /invite ?`
* tickTime: _number_, default: `1000 // plugins update() method interval in ms`
* pluginsDir: _string_, default: `./plugins // path to the plugins directory`
* plugins: _strings array_, default: `[] // plugins to load`

## Sample configuration
``` json
{
	"server": {
		"host": "irc.pirc.pl",
		"port": 6667
	},

	"bot": {
		"nick": "mybot",
		"userName": "bot",
		"realName": "Welcome to the Hell!"
	},
	"channels": ["#mychannel", "#friendschannel", "#abuse"],
	"plugins": ["logger", "weather"]
}
```