#lluver server object
Returned by `lluver.create`

##Methods

###server:start()

Initializes the server based on its settings. 

**Note:** The server won't start actually running until `lluver.run()` is called! 


###server:stop()

Closes the server. The object itself won't be removed, so you can spin it up again with `server:start()`


###server:get("/api/path", function callback({req}))

Routes every http GET request on that path to your callback. 


Example: 
```lua
local lluver = require"lluver"

local serv = lluver.create()
serv:get("/headers", function(req)
	for name, value in pairs(req.headers) do 
		print(name, value) 
	end 
end)
serv:start()

lluver.run()
```
Prints all headers to the console. 

##Structures

###Request
A table containing all information about a http request. 
####req object
```lua
req = {
	client, --lluv client object
	params, --get parameters (i.e. /path?hello=world)
	path, --full url path (i.e. /path?asd=fgh)
	method, --http request method (GET, POST, etc)
	headers --table containing all the http headers (i.e. {Accept-Encoding = "gzip, deflate, sdch"})
}
```

##Response
####req object
```lua
resp = {
	code, --response code (i.e. "404")
	headers, --get parameters (i.e. /path?hello=world)
	body, --body of the response (i.e. "Hello world!" or some json)
	headers --table containing all the http headers (i.e. {Accept-Encoding = "gzip, deflate, sdch"})
}
```

##Properties (with examples)
```lua
lluver.host = "127.0.0.1" --ip the server should run on
lluver.port = 8080 --port the server should run on

lluver.routes = { --table that contains all the routes and their callback functions. 
	GET = {
		"/hi" = function() return "sup" end --if you were to create it manually
	}
}

lluver.defaultResponse = { --default respone parameters
	code = 200,
	{"Content-Type", "text/plain"}
}

lluver.defaultErrorResponse = { --default respone to give when no route is set for the given request
	code = 404, 
	body = "404 Not Found"
}
```