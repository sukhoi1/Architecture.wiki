[Useful-Notes](https://github.com/sukhoi1/Useful-Notes/wiki)

1. SOLID principles;
2. REST architecture;
3. Design Patterns;
4. n-layer architecture, distributed systems (web services, hybrid application, sessions management, web farms), testing;
5. Understanding concepts: SignalR, NServiceBus, MSMQ;
6. UML.

***
* web services;
* hybrid application - NServiceBus (on-off premise);
* sessions management, web farms - load balancer).

MSMQ will resolve following common issues:
* temporary unavailability of a service: messages are persisted on the disk and will be de-queued when the service becomes available again, so no messages are lost;
* peak load (won't stop working under the heavy load).