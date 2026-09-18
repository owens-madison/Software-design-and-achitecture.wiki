**Places objects inside wrapper objects containing additional behaviors to attach to the original object.**


***
* When an object’s behavior needs to be changed, one may consider using inheritance (extending a class using subclasses), but this choice comes with certain limitations:
> * Inheritance is static, meaning that an object from a given subclass needs to be completely replaced if one wishes to change its behavior at runtime.
> * A subclass can only extend / inherit from one class, meaning it cannot inherit behaviors from other classes.
* Alternatives to inheritance are Aggregation and Composition, both of which allow an object to reference and delegate work to another.
> * With inheritance, the object itself must be able to do that work either through its subclass’ or parent class’ methods.
* Through Aggregation and Composition, the referenced ‘helper’ object can easily be switched out for another, and multiple can be used, allowing for the original object to have access to many other behaviors not in the scope of its (sub) class / parent class.


***
## Elements
* The Wrapper: The object that references (wraps) another. (also an alternative nickname for this design pattern).
> * The wrapper’s reference field (used to reference a given object) must accept any object of the desired objects’ interface.
> * The wrapper contains the same set of methods as the referenced object, and forwards all those received requests to it. 
> * Decorators can be added as an additional layer between the wrapper and the wrapped object.. 
> > * Decorator classes may carry out some operation, potentially altering the result, before or after transferring the request to the wrapper
* The Component: The common interface to be implemented by both the referencing (wrappers) and the referenced (wrapped) objects.
> * The elements that will implement this interface are: 
> > * The base decorator (referencing object / wrapper).
> > * The concrete decorator(s) (a decorator that adds another behavior, and may be layered on top of the the base or another concrete decorator).
> > * The concrete component (referenced object / wrapped).
> * The element that needs to reference an object of this interface type is the base decorator.
* A Concrete Component: A class whose object may be referenced (wrapped).
> * The concrete component defines basic behaviors, which may be altered by concrete decorators.
* The Base Decorator: The (wrapper) class that has a (reference) field accepting the common interface for the objects we want to reference. 
> * This reference field will be able to contain both concrete components and decorators.
> * This base decorator class will transfer requests to the referenced object.
* A Concrete Decorator: A subclass of the base decorator, defining extra behaviors that can be added to the base decorator dynamically by executing its own behavior either before or after calling the parent method (or other concrete decorators).
* The Client: The code that wraps an object in another (or others).
> * The client may wrap objects in multiple layers of decorators as long as they are all compatible with the wrapped object’s interface.


***
## Implementation Steps
1. Ensure that the business logic can be represented as a primary component with multiple optional layers over it.
2. Identify which methods are common to both the primary component and the optional layers. 
3. Create an interface that declares all of those common methods.
4. Create a concrete component class, and within it define the same methods that are in the interface.
> * Objects of this class may be referenced, and have additional behaviors added to it by the decorators. 
5. Create a base decorator class, and within it include a field to store a reference to an object of the interface type.
> * The base decorator must transfer all requests to the referenced object.
6. Ensure that the concrete component class and the base decorator class both implement the interface.
7. Create concrete decorators by extending the base decorator.
> * Concrete decorators must execute their behavior before or after calling the parent method, which always transfers the request to the referenced concrete component class object.
8. The client code is now responsible for creating the decorators and composing objects. 



***
## Best Use Cases
* When additional behavior needs to be assigned to objects at runtime, without breaking the code that depends on them.
> * Allows the business logic to be structured into layers and for a decorator to be created for each one, meaning that objects can be composed of various combinations of the business logic at runtime. 
> * Since all the objects follow a common interface, the client code can treat them all the same regardless of their composition.
* When extending an object’s behavior using inheritance it is inconvenient or impossible
> * For example, it is impossible to extend a ‘final’ class (a class that has the ‘final’ keyword, as it’s literally used to prevent a class from being extended further).
> * In the case of a final class, extending an object’s behavior would require wrapping the object’s class (now the concrete component) with a decorator (a base decorator + a concrete decorator(s)).


***
## Pros and Cons
### Pros
* An object’s behavior can be extended without making a new subclass.
* Responsibilities can be added to or removed from objects at runtime.
* An object’s behavior can be mixed and matched through layering different decorators.
* Follows the Single Responsibility Principle, as a previously monolithic class containing all the behavior variants is now divided into smaller classes, each addressing a specific behavior.
### Cons
* It may be hard to remove a specific decorator from the concrete component object’s stack
* It is hard to implement a decorator in such a way that its behavior is not dependent on the order stack.
* The code initiating and configuring the layers may be bulky.