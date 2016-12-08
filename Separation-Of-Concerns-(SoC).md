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
* Controller: controller factory, controller (handles incoming requests);
     * Action invoker, Action, action result;
     * Routing;
     * Filters;
* View: view engine, view class;


ControllerBase, IController