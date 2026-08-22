## Inheritance 
* Allows a new (child / sub) class to inherit, override, and add to the properties and methods of an existing (parent / super) class.
* Enables code to be reused and organized hierarchically.

***
## Polymorphism
**The ability of a piece of code to work with multiple types.**

### Parametric polymorphism
**A piece of code whose parameter accepts generic arguments of any type and will behave identically.**
* The pieces of code are referred to as parametrically polymorphic / general functions and parametrically polymorphic / generic datatypes.
* The compiler compiles the generic / polymorphic code into a monomorphic code for the type given (monomorphization). If the same function is run, once with an int as the argument, and the other with a string as the argument, the compiler will create a new function for each (i.e identity_int and identity_string) and run it accordingly. 

### Ad hoc Polymorphism
**Multiple functions that share the same name or operator, but each have specialized implementations for different parameter argument types.** 
* Example: ‘+’ performs addition for numbers, but string concatenation for text.
* The compiler or runtime system selects the correct function implementation based on the argument type(s) passed. 
* Function overloading is an example of ad-hoc polymorphism: 
> * Multiple functions can be defined with the same name, but with different signatures (the number, order, or types of parameters).
* Interfaces are an example of ad-hoc polymorphism: 
> * Different classes can implement an interface, which has abstract properties and methods, and provide concrete code for those same properties and methods. 

### Subtype polymorphism
**Code that is flexible enough to accept a family of related types.**
* Subtyping: The values of a given type (subtype B) may be used in place of another type (regular type A), meaning that if A and B were objects, subtype object B should have all of the properties and functionalities that object A has (and is allowed to have more), allowing them to be used interchangeably in a given context. 
> * Inheritance is an example of subtyping:
> > * The Kitten, Bunny, and Puppy, classes inherit from the Pet class, meaning that if there were an array that only accepted Pet object types, any of these types could be included in that array, including the generic Pet, or the ‘sound’ function could be called on a Pet object type or subtype. 
* Substitutivity: A function can substitute type A with its subtype type B as an argument without causing a type error.
* Subtyping (**interface** relationship) vs Inheritance (**implementation** relationship):
> * Subtyping: Type B is a subtype of type A if it has the same functionality and they are both interchangeable. 
> * Inheritance: Class A inherits from Class B to avoid rewriting the same code that is already in B. 

### Coercion polymorphism (casting)
**Transforming a data type to another.**
* Implicit casting: The compiler casts the data (float a = 2.5; int b = a;) // could cause issues 
* Explicit casting: You manually prefix the cast (float a = 2.5; int b = int(a)) // fine because explicitly asked for, even if data is lost


### Compile-time / static polymorphism (method overloading)
**The compiler determines which method, amongst multiple methods in the same class with the same name but different signatures, to execute based on the provided arguments.**
* Method overloading is achieved by changing the parameter list (the order, number, or types of parameters) of methods that have the same name. 
* Changing only the return type will not override a method - the compiler will not be able to tell which one to call, but overloaded methods can have different return types.

### Run-time / dynamic polymorphism (method overriding)
**A sub / child class provides a specific implementation of a method inherited from a super / parent class, both having the same name and parameters.**
* Overridden methods must have the same name and parameters, and the return types must be the same or a subtype of the super / parent method’s return type. 
* Static methods cannot be ‘overridden’ but are ‘hidden’.

## Abstraction
**Using an interface to hide the implementation details of a feature and only expose what is essential for its use.**
* Data abstraction: Hides the internal (private) data of an object by providing a simplified view or access through an (public) interface.
* Process / Behavioral abstraction: Hides the internal (private) details about the functions of an object and provides simplified ways to access / use them via a set of (public) interfaces.

## Encapsulation
**The organization of related data and methods (members) into a defined interface (class) that hides its implementation details.**
* The limitation of access to data and methods through access modifiers (i.e private, public, protected, getters and setters, etc.).