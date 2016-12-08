* Http: ASP.NET life cycle events;
* Model: Model, View Model, Auto mapper, Model binder (do not confuse with DI);
* Controller: async controller, controller, controller factory (handles incoming requests);
     * Action invoker, action, action result;
     * Routing, routing table;
     * Filters (4 types): authorization, action, result, exception;
* View: view engine, view class, (html helper method, inline code, partial view, action result);
* request pipeline, http-module (httpModule configuration section in web.config), http-handler;
* State;

***
Questions/Facts: 

1. Choosing between a custom handler and a custom module.
2. A custom HTTP handler configured to serve .png and .jpg files is the best way to add a watermark;

***
Classes/Interfaces:
* HttpApplication, HttpContext;
* IHttpModule
* ControllerBase, IController
* MvcHandler, IHttpHandler, HttpTaskAsyncHandler

Examples: session and authentication modules

### Async vs. Task Paraller
* network-bound or I/O-bound 
* rather than CPU-bound