**The Gang of Four are design patterns developed by Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides (the Gang of Four) that provide a common vocabulary and systematic approach to solving recurring design problems in object-oriented software development.**

## The Importance of Design Patterns 
* Develops a deeper architectural intuition
* Develops problem-solving skills
> * Design patterns provide a mental framework for approaching already-identified complex design issues.
> * Learning how to identify said issues and implementing the most appropriate design pattern(s) improves the software architecture, and helps to make it more scalable and maintainable.
* Improves communication
> * Design patterns provide a common vocabulary when working with others that understand them, making discussions about design choices more concise, clear, and efficient. 
* Improves code comprehension
> * Understanding patterns helps to better understand codebases all around, even if they’re unfamiliar, as you’ll be able to recognize the underlying patterns. 
> * This facilitates debugging, refactoring, and extending code. 
* Improves code quality and maintenance
> * Implementing patterns also promotes the implementation of best practices, i.e loose coupling and high cohesion. 
> * This makes the code more modular, easily testable, less prone to bugs, and easier to modify and maintain.
* Contributes to architectural fluency
> * Understanding patterns helps to comprehend and design complex software architectures, as it encourages thinking at a higher level of abstraction.
> * This helps in making decisions about system structure and component interaction. 
* Accelerates development
> * Using established patterns to solve known problems improves efficiency by not having to (re)invent a solution, leading to faster development cycles. 
* Career advancement
> * Being proficient in design patterns is a valued skill in the software industry, as it demonstrates a commitment to quality engineering, architectural thinking, and the ability to contribute to complex projects. 

***

**The design patterns are divided into three categories: Creational, Structural, and Behavioral.**

***

## Creational Design Pattern
**Creational design patterns address object creation.**
* Their primary goal is to abstract the instantiation process in order to make the system independent of how its objects are created, composed, and represented.
* Hides the complexities of object creation.
* Provides more control over the creation process.
* Increases the system’s flexibility. 
* The 5 Creational design patterns are Singleton, Factory, Abstract Factory, Builder, and Prototype. 

***

## Structural Design Pattern
**Structural design patterns address the composition of classes and objects in order to form larger structures.**
* Focuses on how objects are assembled in order to build more complex systems, while still ensuring flexibility and scalability.
* Helps to organize classes and objects into larger structures.
* Often involves concepts such as inheritance and composition in order to define relationships between entities and ensure that changes are as isolated as possible to not impact other parts of the system. 
* The 7 Structural design patterns are Adapter, Composite, Proxy, Flyweight, Facade, Bridge, and Decorator.

***

## Behavioral Design Pattern
**Behavioral design patterns address algorithms and the assignment of responsibilities among objects.**
* Describes how objects communicate and interact in order to accomplish a task
* Aims to define efficient, flexible, and loosely coupled communication between objects so that they can collaborate without being overly dependent on another’s concrete implementation.
* Focuses on the flow of control and data between objects. 
* The 11 Behavioral design patterns are Template Method, Mediator, Chain of responsibility, Observer, Strategy, Command, State, Visitor, Interpreter, Iterator, and Memento. 