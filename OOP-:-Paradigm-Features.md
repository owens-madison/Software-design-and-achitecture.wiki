## Abstract Classes
**An abstract class is a template / blueprint that defines the methods and variables of a specific class or category of objects.**
* For a class to be abstract, it must either:
> 1. Be defined using the ‘abstract’ keyword;
> 2. Inherit from the ‘abstract’ type;
> 3. Contain at least one abstract method (a method that just has a signature, but no implementation / internal code) in its definition. 
* Classes that are defined as abstract cannot be directly instantiated (create objects from it).
* Subclasses (concrete classes) that extend (inherit from) that parent abstract class must be created to provide concrete code for the parent’s abstract members (methods and / or properties), which can then be instantiated. 
> * Concrete Classes: 
> > * This is the default type of class. It contains no abstract members and can directly be instantiated (have objects created from it)
> > * If a concrete class inherits from an abstract class, it must provide an implementation (internal code) for all abstract methods declared in its abstract parent class
* Abstract properties can only be declared in abstract classes.

***

## Abstract methods
**Abstract methods have a signature with no implementation body.**
* Abstract methods are only used in abstract classes, and are meant to specify when a subclass MUST implement a method, providing specific code for it. 
* The abstract methods implemented in the subclasses will have the same access modifier, signature (method name and parameter list), and return type as that of the parent class. 

### Abstraction vs Encapsulation
* Abstraction: Provides a template for data as a class to be defined later by a subclass, from which objects can be created
* Encapsulation: Groups, hides and protects an object’s members (data and methods which include implementation details and states) through access modifiers (and public methods), whose logic is defined by a class.

***

## Concrete Classes
**This is the default type of class. It contains no abstract members (meaning all methods have implementation / internal code, and no properties are declared as abstract) and can directly be instantiated (have objects created from it).**
* If a concrete class inherits from an abstract class, it must provide an implementation (internal code) for all abstract methods declared in its abstract parent class.
* If a concrete class inherits from an abstract class, it can also override the methods of that abstract parent class. 

***

## Scope / Visibility 
**The accessibility or visibility of variables, functions / methods, or any other element within a program in the context in which they are defined (i.e classes), as controlled through access modifiers.**
* Public: The element can be accessed from anywhere and by anything in the program, both in and outside of the class it's defined in. 
* Protected: The element can only be accessed by elements within its same class and within its subclasses. 
* Private: The element can only be accessed by other elements within its same class. It is not accessible to other classes, even if they are subclasses of that class.

***

## Interfaces
**A description of all the common functions, and potentially fixed constants (but NO variables), that a related group of classes must have in order to be considered a ‘X’.**
* An interface can have fixed constants, which are always public, static, and final, meaning it is an immutable value that will be the same for all classes implementing the interface. 
* All interface functions are PUBLIC, and do not need to be prefixed with the ‘public’ access modifier.
* Interface functions have no implementation, simply a signature (function name and parameter list), return type, and empty curly braces ( {} ). 
* Classes that implement interfaces must implement ALL the functions defined in that interface, and also have the right to add more. 
* Classes can implement multiple interfaces, but can only inherit from one other super / parent class. 
