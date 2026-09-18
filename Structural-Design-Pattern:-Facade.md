**Provides a simplified interface to a library, framework, or any other complex set of classes.**


***
* Normally, using objects from a library (or framework or another complex set of classes) means initializing them, keeping track of dependencies, ensuring methods are executed in the right order, etc.
> * This tightly couples the application’s business logic to the implementation details of the library, making the code harder to comprehend and maintain 
* Implementing a facade provides a simple interface to the complex library system.
> * The facade normally provides a more limited functionality in comparison to the full system, but the features included are the ones that the client needs.


***
## Elements
* The Facade: A class that provides a more convenient point of access to a target system’s functionality(s), as it knows where and how in the system to direct the client’s request.
> * Encapsulates the target system’s functionality, hiding it from the rest of the code and facilitating access to it.
* An Additional Facade: An additional facade class that can be created in order to prevent complicating a single facade with too many unrelated features. 
> * Additional facades can be used by both clients and other facade classes. 
* The (target) System (or the Complex Subsystem): A set of various classes, and therefore objects that operate within a system. 
> * The target system’s classes are not aware of the facade’s existence; they only communicate with each other within the bounds of the system.
* The Client: Uses the facade rather than directly calling the target system’s objects.


***
## Implementation Steps
1. Verify that it is possible to provide a simpler interface than that of the original system.
> * The facade interface should make the client code independent from many of the system’s classes. 
2. Create a new facade class that redirects calls from the client code to the appropriate system objects.
> * The facade should be responsible for initializing the system and managing its life cycle, unless the client code already handles this. 
3. Make all, or at least as much as possible, of the client code only communicate with the system via the facade.
> * This way, the client code is protected from any changes made to the system code, and only the facade code will need to be modified. 
4. If the facade class becomes too big, consider extracting part of its behavior to a new facade class.


***
## Best Use Cases
* When upgrading versions of, or potentially replacing, the target system, the only thing in the code that would have to change would be the implementation of the facade’s methods. 
* If a more limited but straightforward interface to a complex system would be beneficial.
* If you want to structure a system into layers, as each layer can be separated into a facade and then communicate to each other.


***
## Pros and Cons
### Pro
* Client code is isolated from the complexity of a given system.
### Con
* A facade can become a ‘god object’ coupled to all classes of an app.