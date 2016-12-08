* Separation Of Concerns (SoC) - a development concept of splitting a program (code? solution?) into sections;
* Loose coupling (close to SoC) - limit amount of interdependencies;
* N-tier is an example of SoC;
* Layer - logical grouping code;
* Cross-cutting concerns;

### Layer
* Domain 
* Data Access
* Business
* Service
* Representation

***

* Http:
* Model: Model, View Model, Auto mapper, Model binder (do not confuse with DI);
* Controller: async controller, controller, controller factory (handles incoming requests);
     * Action invoker, action, action result;
     * Routing, routing table, ;
     * Filters (4 types): authorization, action, result, exception;
* View: view engine, view class, (html helper method, inline code, partial view, action result);
* Module;
* Handler: MvcHandler, IHttpHandler;
* State;


ControllerBase, IController

### Async vs. Task Paraller
* network-bound or I/O-bound 
* rather than CPU-bound