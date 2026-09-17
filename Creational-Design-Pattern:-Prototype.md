**Allows existing objects to be copied, yet without being dependent on their classes.** 
* Normally to copy an object, you create a new object of the same class, and copy the values from the 1st object for all the 2nd objects fields.
> * This is an issue because:
> > 1. Some of the object’s fields may be private / not visible from outside the scope of the object itself. 
> > 2. You’re dependent upon the original object class’ code in order to duplicate it.
> > 3. The object may have a large number of fields and possible configurations.
* This design pattern declares a common interface for all objects that support cloning, which allows an object to be cloned without coupling code to the original object’s class. 
* This interface normally just contains a single ‘clone’ method, which creates an object of the current class, and carries over all the field values of the old object into the new one.
> * This includes private fields, as most programming languages allow objects to access private fields of other objects of the same class. 
* An object that supports cloning is called a prototype.
* When a clone of a specific object, configured in any given way, is needed, then a prototype is cloned rather than constructing a new object and copying values over manually.
> * The client can produce a copy of any object that follows the prototype interface, by therefore calling the .clone() method on the object. 
> * Concrete prototype: the class that implements the common interface cloning method, copying the original object’s data.  
* A Prototype Registry can also be built, which is a set of (frequently used) pre-built objects (prototypes) that are ready to be copied.
* This design pattern could be used in place of numerous subclasses for complex classes.
> * If a complex class has many different configuration possibilities, then every common configuration may be organized into subclasses within their constructors. 
> * By implementing the prototype design pattern, the client can rely on pre-built objects that already have the desired configuration, rather than instantiating a subclass. 

***
## Implementation Steps
1. Create the prototype interface and within it declare the ‘clone’ method.
> * An alternative to this would be adding the ‘clone’ method to all the classes of an existing class hierarchy. 
2. The class that supports prototyping must declare an alternative ‘prototype’ constructor that accepts an object of that same class as an argument to be used in its constructor. 
> * The constructor must copy the values of all the passed object's fields, and pass them to the newly created instance. 
> * Note: If a subclass is being cloned, then the parent constructor must be called so that it as a superclass can handle the cloning of the subclass’ private fields.
> * If the programming language does not accept method overloading, then an alternative ‘prototype’ constructor won’t be able to be created, so the cloning of the object’s data must be moved into a ‘clone’ method. 
3. To clone an object, either use the ‘new’ operator and use the prototypical constructor (pass the desired object of the same class as an argument), or the .clone() method on the desired object. 
4. A prototype registry may be created to store frequently used prototypes.
> * This may be done via a factory class, or by placing it in the base prototype class with a static method to fetch the desired prototype.
> > * If the base prototype + static method option is chosen, then the mythos should search for the prototype based on the search criteria that the client code passes to the method, i.e a string tag or a set of search parameters.
> * Once the prototype is found, the registry should clone it and return its copy to the client.
> * This can be used to replace direct calls to the subclasses’ constructors in existing code. If this is the case, these calls should be replaced with calls to the prototype registry’s method.

***
## Pros and Cons
### Pros
* Objects can be cloned without coupling code to their concrete classes.
* Reduces repeated initialization code via cloning pre-built prototypes.
* Facilitates the repeated creation of complex objects.
* Provides an alternative to inheritance when dealing with prefigured configurations for complex objects.
### Cons
* Cloning objects that have circular references (references that reference each other, or a series of references in which the last references the first) may be challenging. 