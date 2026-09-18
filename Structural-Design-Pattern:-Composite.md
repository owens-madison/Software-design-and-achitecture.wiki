**Allows for a request to be passed recursively down a tree of simple and complex objects.**
> Note: This design pattern should only be used when the core model of the application can be represented as a (upside down) tree.


***
* Allows a request to run recursively over all the components of a tree of objects.
> * Recursion: A loop function that includes a call to itself, but also includes an exit condition to avoid an infinite loop. 
> * This is beneficial because the client code will not be tightly coupled to the concrete objects composing the tree; the common interface allows for the recursive composite method to be passed down the object tree. 


***
## Elements
* The Component Interface: Describes the operations that are common to all objects of the object tree, no matter the complexity of the object. 
* A Leaf: An element of the object tree that does not have any sub-elements; it is an exit condition.
> * It’s normally at this point, within the exit condition, that most of the work is done.
* A Container: An element that has sub-elements, which may be leaves or other containers.
* A container should not know, and therefore not be tightly coupled with, the concrete classes of its children.
> * The container should communicate with its sub-classes only via the Component Interface.
* The Client: Works with all elements through the Component Interface.


***
## Implementation Steps
1. Ensure that the core model of the application can be represented as an upside down tree structure, breaking complex objects down into less complex ones.
2. Create the Component Interface with a list of methods that are applicable to all objects, no matter the complexity. 
3. Create 1 or multiple different leaf classes to represent simple objects.
4. Create 1 container class to represent complex objects.
5. Within this class, create an array field to store references to its sub-classes. 
> * The array must be able to store both leaves and containers, so ensure that it is declared with the Component Interface type.
> * Keep in mind that the container should be delegating most of the work to its subsequent sub-classes. 
6. To this class, add the methods for adding and removing elements to / from the container’s array of subclasses.  


***
## Best Use Cases
* This design pattern should be used when the client code needs to treat both simple and complex objects uniformly. 


***
## Pros and Cons
### Pros 
* Facilitates working with complex tree structures, as polymorphism and recursion can be leveraged. 
* Follows the Open / Closed Principle, as new element types can be introduced to the program / application (object tree) without breaking the existing code.
### Cons
* It may be difficult to provide a common interface for classes whose functionalities differ too much. 
* Doing so would require overgeneralizing the Component Interface, making it harder to understand.