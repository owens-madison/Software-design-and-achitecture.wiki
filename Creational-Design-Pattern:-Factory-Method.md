**Provides an interface for creating objects in a superclass, but allows subclasses to alter the type of the object that will be created.** 
* Replaces direct object construction calls with calls to a factory method, which will then create and return the appropriate object. 

***
## Elements
* **Creator: The class that declares the factory method that returns new product objects.**
> * The return type of the factory method must match the target product interface. 
> * The factory method may be declared as ‘abstract’ in order to force its subclasses to provide implementation details for the method, or the factory method may have a default return type. 
> * The Creator’s primary responsibility is NOT creating products; 
> * The creator class normally also has some core business logic related to the products. 
> * The factory method helps to decouple logic from the concrete product classes. 

* **Concrete Creator: A subclass that overrides the base factory method so that it returns a different type of product.** 
* **Product: The interface that is implemented by all objects that can be produced by the creator and its subclasses.** 
* **Concrete products: Classes that implement the product interface.** 

***
* The name of the factory method must also be the same as the product’s method name, so that the product method can override the factory method.
* In order for subclasses to return different types of products, the products must have a common base class or interface. 
* The factory method in the base class should have the interface as its return type. 
* This design pattern should be used when the exact types and dependencies of objects are not known beforehand. 
* Product construction code and the code that actually uses the product are separated, making product construction more easily extendable. 
* In order to add a new product type, only a new subclass with a method to override the factory method needs to be created.

***
## Implementation Steps for Pre-Existing Code
1. Make all products follow the same interface; the interface should make sense in every product. 
2. Add an empty factor method inside the creator class.
> * The return type of the method should match the common product interface.
3. In the creator code, find all references to the product constructors, replace each with a call to the factory method, and then place the product creation code into the factory method.
> * At this point, the factory method code will probably be a long switch statement of product creation codes, but this is okay and will be fixed. 
4. Create a set of creator subclasses for each type of product listed in the factory method, and override the factory method in the subclasses with the appropriate product creation code from the factory method (removing it from the switch statement). 
5. The factory method should now be empty, but if there is one remaining product for which a subclass cannot be created, then it can be the default behavior of the factory method. 

***
## Pros and Cons
### Pros
* Avoids tight coupling between products and their creation.
* Follows the Single Responsibility Principle as this design pattern’s sole responsibility is centralising product creation code.
* Follows the Open/Closed Principle, as new kinds of products can be introduced to the program without breaking the existing code.

### Cons
* The code may become more complicated as new subclasses need to be created in order to implement this pattern
> * This pattern works best when it is being introduced to a pre-existing hierarchy of creator classes. 