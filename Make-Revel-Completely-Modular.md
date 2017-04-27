# Template Engine Abstraction Layer
```
type TemplateEngine interface {
	// #ParseAndAdd: prase template string and add template to the set.
	//   arg: basePath *BaseTemplate
	ParseAndAdd(basePath *BaseTemplate) error

	// #Lookup: returns Template corresponding to the given templateName
	//   arg: templateName string
	Lookup(templateName string) Template

	// #Event: Fired by the template loader when events occur
	//   arg: event string
	//   arg: arg interface{}
	Event(event int, arg interface{})

	// #IsEngineFor: returns true if this engine should be used to parse the file specified in baseTemplate
	//   arg: engine The calling engine
	//   arg: baseTemplate The base template
	IsEngineFor(engine TemplateEngine, baseTemplate *BaseTemplate) bool

	// #Name: Returns the name of the engine
	Name() string
}
type Template interface {
	// #Name: The name of the template.
	Name() string // Name of template
	// #Content: The content of the template as a string (Used in error handling).
	Content() []string // Content
	// #Render: Called by the server to render the template out the io.Writer, args contains the arguements to be passed to the template.
	//   arg: wr io.Writer
	//   arg: arg interface{}
	Render(wr io.Writer, arg interface{}) error
	// #Location: The full path to the file on the disk.
	Location() string // Disk location
}

```
Register new template engines by doing
```
func init() {
	RegisterTemplateLoader(GO_TEMPLATE, func(loader *TemplateLoader) (TemplateEngine, error) {
		
		return &GoEngine{
			loader:               loader,
			templateSet:          template.New("__root__").Funcs(TemplateFuncs),
			templatesBylowerName: map[string]*GoTemplate{},
			splitDelims:          splitDelims,
		}, nil
	})
}
```
The engine for the template will return a `Template` instance, the `Template` instance is used to `Render` the template to an io.Writer

# Server Engine Abstraction Layer (Server-engine.go)
```
type ServerEngine interface {
    // Initialize the server (non blocking)
    Init(init *EngineInit)
    // Starts the server. This will block until server is stopped
    Start()
    // Fires a new event to the server
    Event(event int, args interface{})
    // Returns the engine instance for specific calls
    Engine() interface{}
    // Returns the engine Name
    Name() string
    // Returns any stats
    Stats() map[string]interface{}
}
type EngineInit struct {
    Address,
    Network string
    Port     int
    Callback func(ServerResponse, ServerRequest, ServerWebSocket)
}

```

Initialize with
```
func init() {
    RegisterServerEngine(&GOHttpServer{})
}
```
Revel initialize the server engine through the `Init` function, this is called before the `revel.OnAppStart` functions are called. Then the `Start` function is called , this function is not expected to ever return until the application is done running. The ServerEngine is expected to communicate with Revel through the `EngineInit.Callback`, passing in a `ServerRequest`, `ServerResponse` , `ServerWebsocket` objects

Other Server Engine interfaces
```
    // Callback ServerRequest type
    ServerRequest interface {
        GetRaw() interface{}
        Get(theType int) (interface{}, error)
        Set(theType int, theValue interface{}) bool
    }
    // Callback ServerResponse type
    ServerResponse interface {
        GetRaw() interface{}
        Get(theType int) (interface{}, error)
        Set(theType int, theValue interface{}) bool
    }
    // Callback WebSocket type
    ServerWebSocket interface {
        MessageSendJson(v interface{}) error
        MessageReceiveJson(v interface{}) error
    }
)
```

Additional interfaces that may be implemented by the engine
```
    // Expected response for HTTP_SERVER_HEADER type (if implemented)
    ServerHeader interface {
        SetCookie(cookie string)
        GetCookie(key string) (value ServerCookie, err error)
        Set(key string, value string)
        Add(key string, value string)
        Del(key string)
        Get(key string) (value string)
        SetStatus(statusCode int)
    }

    // Expected response for FROM_HTTP_COOKIE type (if implemented)
    ServerCookie interface {
        GetValue() string
    }

    // Expected response for HTTP_MULTIPART_FORM
    ServerMultipartForm interface {
        GetFile() map[string][]*multipart.FileHeader
        GetValue() url.Values
        RemoveAll() error
    }
    StreamWriter interface {
        WriteStream(name string,contentlen int64, modtime time.Time, reader io.Reader) error
    }

```


Suggestions / ideas
- [x] Remove `Request`, `Response` from the stacks, Just have the `Controller` initialized with these objects and set them when controller is initialized.
- [x] Modify stack table to accept more parameters like setting a maximum number of stored instances of an object.
- [X] Add GetCookie to the `Request` object
- [X] Remove the http "cookie" from the request, modify getParam getForm getCookie, and consolidate into a single param call
