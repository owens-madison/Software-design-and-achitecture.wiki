Inversion of Convertrol
AKA Hollywood Principle 

## Dependency
* Anything in a program that another piece of code relies on to function.

## Inversion of Control (IoC)
* Inverts the ‘control’ over (responsibility of) creating the dependency from inside a piece of code to outside the piece of code.
* AKA the 'Hollywood Principle'.

## Dependency Injection (DI)
* Give the piece of code the dependency rather than having it create it itself, removing that responsibility from the piece of code. 
* **Dependency injection is a technique for implementing Inversion of Control, although I admit that I have trouble distinguishing the two.**

### An example of both
* In a class, having the dependency be a part of its constructor (meaning that it will be provided, and therefore already created, externally at the instantiation of the class object), rather than created within the object. 

### A distinction between IoC and DI
* IoC focuses on who is responsible for providing the dependency. 
> > In the example given, whatever instantiates the object is responsible rather than the object itself.
* DI focuses on how the dependency is injected. 
> > In the example given, the dependency is injected by the object constructor rather than by a method within the object.
