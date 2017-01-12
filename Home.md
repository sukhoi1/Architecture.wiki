[Useful-Notes](https://github.com/sukhoi1/Useful-Notes/wiki)

Tmp:
* SOA - service oriented architecture;
* Windows azure - off-premise capabilities;
* Service bus;
* A hybrid solution;
* WebSockets fact: messages passes are smaller because there is minimal header information;
* (? check) Using handlers can not provide REST urls, since it consumes file extension (= REST url violation);
* Web.API - REST (+ hypertext tool);
* Web farm, (? check) load balancer (physical) vs. module logical balancing?
* InProc (local), OutProc (SQL server) sessions.

***

1. REST architecture;
2. Design Patterns;
3. n-layer architecture, distributed systems (web services, hybrid application, sessions management, web farms), testing;
4. Understanding concepts: SignalR, **NServiceBus, MSMQ**;
5. UML.

**SOLID** principle should not be part of this section since it is related to development practices and too large.

***
* Web services;
* Hybrid application - NServiceBus (on-off premise);
* Sessions management, web farms - load balancer).

MSMQ will resolve following common issues:
* temporary unavailability of a service: messages are persisted on the disk and will be de-queued when the service becomes available again, so no messages are lost;
* peak load (won't stop working under the heavy load).