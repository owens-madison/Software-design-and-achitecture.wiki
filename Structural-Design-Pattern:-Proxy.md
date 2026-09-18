**Provides a stand-in for a target object, controlling access to it and allowing some process to be run before or after accessing it.**


***
* Useful for objects that consume a lot of resources, but are not needed at all times.
> * This issue could be solved via lazy initialization, but all of the object’s clients would have to execute the lazy initialization code, which would result in a lot of code duplication. 
> > * Lazy initialization: Only create an object when it’s needed rather than right away.
> > * The lazy implementation code could also be placed inside of the object’s class, but this approach is not possible for 3rd party classes. 
* A proxy class implements the same (service) interface as the target service class. 
* The application should pass the proxy object to all of the target object’s clients. 
* When the proxy object receives a client request, then it will create an actual object of the target service class.
* The proxy class is also useful because it provides a way for processes to be executed before or after the logic within the target class, without actually having to change the target class’ code. 
> * For example, a cache can be created in the Proxy to store some value and prevent making requests to the actual service object. 
> * A cache could be created in the service object, but imagine that it is of a 3rd party class.


***
## Elements
* The Service Interface: The interface to be implemented by the target service, and that the Proxy must follow.
* The Service Class: A class containing a given business logic, that implements the Service Interface.
* The Proxy Class: Has the same interface as the Service interface, and has a reference field that contains an object of the desired Service Class.
* The Client: Code that is able to work with both Service and Proxy classes via the same interface.
> * The client should be able to receive a proxy in place of a service object at any point in the code.  


***
## Implementation Steps
1. Create a service interface if there is not one already in place, allowing the proxy and service objects to be used interchangeably. 
> * This may not be possible in pre-existing code because then all of the service’s clients would have to be modified to implement the service interface 
> * An alternative would be to create the Proxy as a subclass of the service class instead, as this way it will inherit the service interface. 
2. Create the proxy class (or subclass, see above), ensuring that it has a field to store a reference to an object of the service class.
> * Normally, the proxy creates and manages the life cycle of the service object, but on rare occasions, a service object may be passed to the proxy from the client via the proxy’s constructor.
3. Add the desired methods to the proxy, remembering that at some point, some work will be delegated to the service object. 
> * Consider adding a creation method that decides whether the client receives a proxy or a real service object (this may be a simple method in the proxy class, or potentially a factory method).
> * Consider implementing lazy initialization for the service object.


***
## Best Use Cases
* When working with a resource intensive service object that is only needed occasionally (can leverage lazy initialization via a virtual proxy).
* When access control(s) needs to be implemented (can limit access to specific clients, by checking if their credentials match some given criteria, via a protection proxy).
* When remote services need to be executed locally (the client’s request can be passed over the network via a remote proxy that hides the network details).
* When a log of requests needs to be kept (via a logging proxy that logs requests before / after passing them to the service).
* When request results need to be, or would benefit from being, cached (recurring requests that always yield the same results can be cached via a caching proxy, using the request parameters as cache keys).
* When it is possible to remove a resource intensive object once it’s no longer in use (via a proxy that keeps a list of clients that referenced the service object or its results).
* > The proxy may periodically go over the clients and verify that they are still active, removing them from the list if not. 
* > If the list of clients is ever empty, then the proxy may remove the service object, freeing up system resources. 
* > The proxy may also check if a client modified the service object, and allow other clients to use the unchanged service object.


***
## Pros and Cons
### Pros
* The service object can be controlled without clients knowing about it.
* The lifecycle of the service object can be managed when not of importance to the client.
* The proxy works even if the service is not ready yet or available.
* Follows the Open / Closed principle, as new proxies can be introduced without changing the service or clients.
### Cons
* The code may become more complicated as a lot of new classes may be added.
* The service’s response may be delayed. 