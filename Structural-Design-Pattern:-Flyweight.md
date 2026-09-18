**Allows for more objects to be fit in the available RAM through sharing common parts of state (data values) between them.**


***
* Intrinsic data: Data that lives within the object and can only be read, not modified, by others.
* Extrinsic data: Data that lives with an object but can be modified by others.
* This design pattern suggests that extrinsic data not be stored inside the object, but rather passed to the specific methods that rely on it. 
> * Only the intrinsic data should remain within the object, which is referred to as a ‘Flyweight’ object. 
> * Removing the extrinsic data and only keeping the intrinsic data may also, hopefully, result in a decrease in the amount of objects, as there are now less object variations.
> * Option 1: The extrinsic data gets moved into the container (potentially the main) object as fields. 
> > * The flyweight objects (which only have the intrinsic data) are stored in the same container object as an array field. 
> * Option 2:  A separate context class may be created to store the extrinsic state (data) for a given object, which references its corresponding flyweight object.
> > * This would only require a single array in the container class, which will be used to hold all the created objects. 
> > * This would not reduce the amount of objects from before, but it would allow for data to be reused (reusing a resource-intensive flyweight object), and for the size of the objects to be smaller. 
* Flyweight objects’ state (data) must be immutable (not modifiable).
> * A flyweight object’s state should be initialized once via its constructor parameters, and have no setters or fields that are public to other objects. 


***
## Elements
* The Flyweight Class: A class that contains the flyaway object’s intrinsic state fields that cannot be shared, and receives the extrinsic shareable states through methods. 
> * Normally, the object’s behavior remains the flyweight class as methods that include the needed extrinsic state values as parameters.
> * Alternatively, the object’s behavior can be moved to the context class, and the flyweight class would be used as a data object. 
* The Context Class: The class that contains the extrinsic state, which is data unique to all concerned objects.
> * When a context class is paired with a flyweight class, that is the ‘full state’ of the ‘original object’ we are looking to replicate while using less memory. 
* The Client: Calculates or stores the flyweights’ extrinsic state.
> * From the client’s perspective, a flyweight is a template object configurable at runtime by passing contextual data to its method parameters. 
* The Flyweight Factory: A factory method that can be created to manage existing flyweight objects. 
* When in place, clients don’t create flyweights directly, but rather call the factory, pass the desired state, and the factory responds by either providing an existing flyweight object with that state or by creating one, storing it, and then providing it to the client.  
> * This method may be placed in the flyweights’ container, in a new factory class, or even inside an actual flyweight’s class as a static method.  


***
## Implementation Steps
1. Divide the fields of the class that will be turned into a flyweight into 2 parts:
> * The intrinsic state (the fields that contain unchanging, and therefore shareable and reusable, data).
> * The extrinsic state (the fields that contain data that must remain unique to each object).
2. Leave the intrinsic state fields inside the class, and ensure that they are immutable.
> * Their initial, and therefore permanent, values should be defined only inside the constructor.
3. Review the methods of the class that use extrinsic state fields; wherever a field is used, replace it with a parameter and use that instead.
4. (Optionally) Create a flyweight factory class to manage the set of flyweights, checking for an existing one before creating a new one.
> * If a factory is in place, clients should only be able to ‘create’ flyweights by making a request to the factory and specifying the desired flyweight intrinsic state.
5. The client stores (or calculates) extrinsic state values, and uses them to call the flyweight object’s (or the flyweight factory class’) methods. 
> * For convenience, the extrinsic state and a field referencing the flyweight object may be moved into a separate context class.
> * This would not reduce the number of objects from before, but would still reduce the amount of memory usage.


***
## Best Use Cases
* When the program must support a large number of objects that struggle to fit in available RAM, and the objects are similar and / or contain duplicate states.


***
## Pros and Cons
### Pros
* Saves RAM in the case that the program uses lots of similar objects. 
### Cons
* CPU cycles may increase as certain context data may have to be recalculated each time someone calls a flyweight method. 
* The code becomes more complicated, and the separation of the entity(s) state may not be understandable at first glance. 