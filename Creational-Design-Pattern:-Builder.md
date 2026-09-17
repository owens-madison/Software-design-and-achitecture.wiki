**Facilitates the construction of complex objects, including different representations (versions), through consolidated construction code steps.** 
* When creating a complex object, it replaces the need for:
> * A large, complex constructor code with lots of parameters (downside being that not all the parameters are needed at all times)
> * A large set of subclasses to cover all the different types of parameters (downside being a potential never-ending list of subclasses)
* This design patterns extracts the object construction code out of its own class, and moves it into separate objects called concrete ‘builders’ 
* The construction of the object is organized into a series of executable steps within a ‘builder’ interface, but not all of the steps are necessary. 
> * Builder Interface: Declares the product construction steps that are common to all types of concrete builders.
> * An object can be built by only calling the necessary steps out of all the ones available. 
> * A builder will never expose the unfinished object while running construction steps, which prevents the client from fetching an incomplete object / product / result. 
* Certain steps may require different implementations, for which case a different, concrete builder class may be created.
> * Concrete Builders: Provide different implementations of the exact same construction steps in order to produce the different desired object.
> * The steps themselves should have the same behavior and therefore be interchangeable, but each step’s implementation is what makes the result different (i.e the steps for building a house and building a castle are identical, it’s just the materials - aka implementations - that they’re made of that makes them different).
> * The objects, or products, produced by the builders do not have to belong to the same class hierarchy or interface. 
* A director class could also be created, which is an extraction of a set of calls to the builder steps to construct the object. 
> * The director class defines the order in which the steps need to be executed, whereas the builder provides the implementation for each step. 
> * The builder class is not strictly necessary; the building steps can be called in a specific order from the client code.
> * It is a good idea to use a director class in order to reuse a certain construction routine.
> * It is a good idea to use a director class to hide the details of product construction from client code. 
> > * The client only needs to associate the (concrete) builder (to get the desired object / product) with a director, launch the construction with the director, then get the result from the builder.
> > * The client associates the builder with the director 1 of 2 ways:
> > 1. Via the director’s constructor parameters.
> > > * The director then uses that builder object for all further construction steps.
> > 2. By passing the builder object to the director’s production method.
> > > * This allows a different builder object to be associated with the director any time something is built. 
* This design pattern should be used in place of having a constructor with too many optional parameters or having several method overloads (same method name but each accepting different types or amounts of parameters).
* This design pattern should be used when the code should be able to create different representations or ‘versions’ of the same object (or ‘product’). 

***
## Implementation Steps
1. Define the common construction steps for building all available / possible product representations (versions), and declare them in the base builder interface.
> * If all the product representations are within a single hierarchy / are all of the same return type, then the method to fetch the constructed product may be placed inside the base builder interface. 
2. Create a concrete builder class for each product representation, and implement the construction steps of the base builder interface. 
If the product family contains different return types, then each concrete builder class must have a method to fetch the result of the construction. 
3. If possible and beneficial, create a director class to encapsulate the common construction steps. 
> * The director class may be tied to a builder object that has the common construction steps shared amongst the product family, or be passed a different builder object in function of the desired product. 
> * The client code creates both the builder and the director objects. Before construction starts, it will pass either the common builder object to the director via the director class’ constructor parameters, or a specific builder object to one of the director class’ specific product construction methods
4. The client can obtain the resulting product either by fetching it from the builder, or directly from the director if all products are of the same return type. 

***
## Pros and Cons
### Pros
* Objects can be built step by step, and the steps can even be deferred or run recursively.
* Common construction code can be reused for different product representations.
* Follows the Single Responsibility Principle, as complex construction code is isolated from the project’s business logic.
### Cons
* Renders the code more complex as this pattern requires creating multiple new classes.
