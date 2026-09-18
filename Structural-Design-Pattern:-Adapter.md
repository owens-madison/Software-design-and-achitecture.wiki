**An object that converts the interface of one object to something understandable for / compatible with another.** 
> **Or**

**An object that converts data into a different format.** 


***
* Wraps the object to hide the complexity of the conversion; the wrapped object should not be aware of the adapter. 
* Two-way adapters are also possible, allowing an object or data to be converted in both directions.


***
## Elements
* The Client: The class that contains the program’s business logic.
* The Client Interface: Describes a protocol that other classes must follow in order to communicate with the client code.
* The Service: A class (potentially 3rd party) that the client cannot use directly because its interfaces are incompatible. 
* The adapter: A class that is able to work with both the client and the service by implementing the client interface and wrapping the service object. 
> * The adapter receives calls from the client, via the client interface, reformats them, and then forwards that now compatible call to the wrapped service object.
> * The client code does not get coupled to a concrete adapter class as long as communication with the adapter is done via the client interface. 
> > * Through the client interface, new adapters can be added to the program without breaking the existing client code.


***
## Implementation Steps
1. There must be at least 2 classes that have incompatible interfaces:
> 1. A necessary service class that cannot be modified (i.e because it’s 3rd party or a legacy class with lots of existing dependencies).
> 2. One / + client classes that would benefit from using the service class.
2. Declare the client interface and describe how it communicates with the service
3. Create the adapter class and ensure that it follows the client interface. Leave the methods empty. 
4. Add a field to the adapter class to store a reference to the service object. There are 2 ways to initialize the service object:
> 1. Add a constructor.
> 2. Pass the object to the adapter when calling one of the adapter’s methods.
5. Implement all the methods of the client interface in the adapter class.
> * Most of the actual processing should be done by (and therefore directed to) the service object.
> * The adapter itself should only handle interface or data format conversions. 
6. The client code should not use the adapter via the client interface, which allows for adapters to be modified or extended without affecting the client code. 


***
## Best Use Cases
* This design pattern should be used when a necessary existing class’ (i.e a legacy or 3rd party class)  code is incompatible with the rest of the code. 
* This design pattern should be used in order to reuse several existing subclasses that lack some common functionality that can’t be added to the superclass (i.e b/c it’s a 3rd party, so we can’t modify the class code).
> * Each subclass could be extended into a child class that contains the missing functionality, but each child class would contain identical code.
> * Rather than doing this, the missing functionality could be placed into a singular adapter class that implements the subclasses’ common interface. 
> * The objects with the missing features would be wrapped inside the adapter, and on the outside, the features would be available. 
> * The target child class objects must have a common interface in order for this to work, and the adapter’s fields should follow that interface.


***
## Pros and Cons
### Pros
* Follows the Single Responsibility Principle, as interface or data conversion code is separated from the program’s primary business logic.
* Follows the Open / Closed principle, as new adapters can be introduced to the program without breaking the existing client code.
### Cons
* The overall code becomes more complex as new interfaces and classes are added.
* When possible, it's simpler to just change the service class directly so that it's compatible with the rest of the client code.