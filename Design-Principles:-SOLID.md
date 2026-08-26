**A set of design principles used when creating object-oriented software**, developed by Robert C. Martin in 2000 (Design Principles and Design patterns).

## S: Single Responsibility principle
**Each class / module should only be responsible for one functionality / solve one problem.** 
* This facilitates testing and maintaining code, and helps to avoid unanticipated side effects from certain changes. 
***

## O: Open-Closed Principle
**Extend a class’s behavior rather than modifying its well-working, pre-existing source code.**
* This may be achieved through inheritance, interfaces, and / or polymorphic substitutions. 
* This requires the class to be coded in a way that is open to extension, meaning the class’s behavior can be added to. 
* This requires the class’s source code to be set, finalized, and closed off to modification. 
***

## L: Liskov Substitution Principle
**Superclass objects should be replaceable by their subclass objects without impacting the correctness of a program.**

* Working example:
> Any Car subclass should be able to be used wherever a Car is required, whether it’s a Ford, Porsche, etc, because those Car subclasses should have all the same behaviors as the Car superclass. 

* Broken example: 
> A Rectangle superclass would not be able to have a Square subclass, because the Square would have to either only accept 1 argument, which will then be identical for the height and width, or accept 2 arguments, but assert that they are the same value. 

> The rectangle superclass allows two arguments of different values, whereas the Square subclass is more strict and only allows 1 value or 2 identical values, meaning that a square cannot be used in place of a rectangle in all scenarios because it is more restrictive. 

* This principle helps to avoid unexpected behavior in polymorphic code, run-time bugs, and renders code more easily extendable and testable. 
***

## I: Interface Segregation Principle
**Multiple smaller, more specific interfaces are better than larger “all-encompassing” ones, where the classes that implement them may not actually need all the included methods.**
* Interfaces should be “client-specific” (tailored to the specific needs of a certain class / type of class).
* Rather than add new methods to an interface, create a new one, as classes can implement multiple interfaces and therefore only implement the classes that have the specific methods that they need.
* This promotes composition and decoupling. 
***

## D: Dependency Inversion Principle
**High-level modules should not depend on low-level modules; both high and low-level module should depend on abstractions, and abstractions should not depend on details.**

* If there is a high level module (i.e a Manager class) and lower-level modules (i.e a Designer class, a Developer class, and a Tester class), then the high level module (Manager class) should not directly depend on the lower level modules (other staff classes). 
* There should be a level of abstraction between the two (an Employee class). 
* That way, when a manager wants to interact with an Employee, like hire an Employee, give them a raise, schedule a meeting, etc, they don’t need to provide details for each lower-level module (i.e hire-designer(), hire-developer(), hire-tester(), etc.).
> > Rather, the abstract Employee class allows the manager to interact with just the Employee (hire-employee(), raise-employee(), meet-employee()), whose actual instantiation may be by a Designer, a Developer, Tester, or any other Employee subclass. 
