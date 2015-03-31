###lluver.create{settings}
Returns a new `lluver server object`. Takes an table as argument to define server settings.  If it's not provided, the default settings are used. 

Example:
```lua
local server = lluver.create{port = 1337}
sever:start()

lluver.run()
```
Server now listens on port 1337. 