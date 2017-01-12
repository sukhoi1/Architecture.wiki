### Distributed application (should be simplified)
A distributed application - a software that runs on two or more computers.

Critical parameters of distributed systems:
* Performance;
* Scalability;
* Availability;
* Reliability.

Example: the client on one machine, the business layer on another and the data access layer on a third machine.

### Integrating web services
* web services - data mechanism WCF and Web.API;
* Web.API is represented as ApiController while MVC as controller Controller;
* For creating REST services, you should use the ApiController because it returns serialized data (XML or JSON-formatted).
* Although ASMX has been superseded by WCF and Web API, many sites still use ASMX to provide their primary web services.
* Web Services Description Language (WSDL) describes messages abstractly and then binds them to a concrete **communications stack**;
* **communication stack** includes network protocol, message type, and message format; and it is defined as an **endpoint**;

### Designing a hybrid application
**A hybrid applcation** is an application that is partially deployed on-premise and partly off-premise.

Two primary hybrid patterns:
* Client-centric pattern in which the client application determines where the application needs to make its service calls. This pattern is generally the easiest to code, but it is also most likely to fail. Any change to either server or client might require a change to the other part.
* Service-oriented architecture (SOA) approach: includes a service bus (AppFabric);
     * the riskier nature of the communications;
     * the concept of a retry;
     * authorization and access are also complicated;
     * plan for consistency and concurrency;
     * manage sequential message handling and life cycles;

### Planning for session management in a distributed environment
* **InProc mode** - **default**, the web sessions are stored in the web server's local memory (default setting, the best performance but is not clusterable. **Сlusterable** = can be shared across multiple servers);
* **StateServer mode** - session is still stored memory, but in a separate process (potentially running on a separate server), connection string required to configure the state server;
* **SQLServer mode** - is shared across multiple servers, persisted in SQL server, but adds latency;
* **Off** - disable session for the entire application;
* Other: Custom (MVC 5 Freeman, CH10), OutProc enables load balancer to send connections to a new server (MVC Exam CH1.2).

### Planning web farms
* Web farms are groups of servers that share the load of handling web requests (are balanced by load balancer).
* High availability if a server in the farm goes down, the load balancer redirects all incoming requests to other servers;
* improves performance by reducing the load each server handles;
* a "sticky session" (load balancer feature) otherwise OutProc session;

***
* on-premise (in the building of the person or organization using the software);
* off-premise (at a remote facility such as a server farm or cloud);
* web farms;
* load balancer
* horizontal scaling, you scale by adding additional nodes to the system. This is a web
farm scenario, in which a number of commodity-level systems can be added or removed as
demand fluctuates. They are served using a load balancer or other piece of network equipment
that determines which server should be called;
* windows Azure provides immediate scalability and it offers an Autoscaling feature;
