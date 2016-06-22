# MCPing
Keep track of your favorite Minecraft servers!

#### What is this?
A online tool that pings the servers you add, and tells you if the servers are open, who is online, motd and more!

### How does it work?
Click "Add Server" to add servers.
This website is based on "Cookies". Make sure "Cookies" are enabled.

#### Link
[mcping.rgghgh.com](http://mcping.rgghgh.com)

#### Credits
* [Minecraft](https://minecraft.net/) by Mojang AB
* [MCAPI](https://mcapi.ca/) Minecraft Server Query API
* [Crafatar](https://crafatar.com/) Minecraft Player Heads API
* [Icons8](http://icons8.com/) icon archive

### Using the API

`GET http://mcping.rgghgh.com/api/<SERVER ADDRESS>/<SERVER PORT>`

will return a json string, for example:
```json
{
  "status": "online",
  "latency": 910.0,
  "motd": "A Minecraft Server",
  "version": "1.10",
  "players": {
    "max": 20,
    "list": [
      {
        "name": "Rgghgh",
        "id": "8354ecdd-7352-4ff4-8d79-7b22f94f94d5"
      },
      {
        "name": "SuperDando",
        "id": "70f5571e-fd78-3c6b-8ee6-19f9e37a9d8a"
      }
    ],
    "online": 2
  }
}
```
if the server is offline (or not found), the returned json will be:
```json
{
  "status": "offline"
}
```