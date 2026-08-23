## Domain Models
**A structured visual representation of a domain that incorporates the vocabulary, key concepts, behavior, and relationships of all of its entities.**
> * Domain: A collection of related concepts, relationships, and workflows.
> * Entity: Every existing thing that is unique and identifiable (i.e a university domain may have entities such as student, professor, course, college, etc.)
> * Entity relationships: A course may contain multiple students, but only one professor. A professor may belong to multiple courses. A college may contain multiple courses, but a course can only belong to one college.


* Domain models are represented by a set of classes and interfaces, with each class / interface representing a specific concept or object within the domain. 
> * Domain models may be mapped out by class diagrams, which helps to depict the real-world visually, through defined entities or conceptual classes, and the associations between said entities. 
* Domain models are used to provide a consistent representation of the problem domain and the business requirements and constraints of the system.
* Domain models are also used to guide the design of the system and to ensure that it accurately reflects the real-world problem it is intended to solve.

***
## Anemic (Domain) Models
**A type of domain model in which the domain objects only contain data (attributes), and lack behavior (methods).**
* Anemic models often are used for Data Transfer Objects (DTOs), and a service layer is used to handle behavior (methods).
* Anemic models are considered an anti-pattern because it violates the principles of encapsulation and separation of concerns: 
> * The behavior (methods) is separated from the data (attributes), whereas they should both be encapsulated together within a single unit. 
> * The behavior (methods) is typically implemented in a separate service layer, which may lead to a complex, tightly coupled, and hard to maintain codebase. 

***

## Domain Language
**The vocabulary used to describe the relationships and constraints between the objects and concepts of a specific domain, and its area of knowledge or business.**
* Domain language is used to provide a common understanding of the problem domain between stakeholders, developers, business analysts, and domain experts.
* Domain language is also used to ensure that the software system accurately reflects the real-world problem it intends to solve. 
* Domain Specific Languages (DSLs) also exist, but are targeted at non-programmers, and are higher-level / more abstract programming languages optimized for a specific domain. 
> * SQL, for example, is a DSL designed explicitly for managing and querying relational databases.

***

## Class (or Type) Invariants
**A set of conditions that must be true at all times for any object of a class.**
* Class invariants are typically defined in the class constructor, and are enforced through private methods and data members that validate the state of the object.
> * Data member: a variable or constant declared inside of a class that represents a property, attribute, or state of an object.
* Class invariants are also checked by the class’ methods before and after any operation that may change the state of the object.
* The invariant may not be ‘true’ / ‘valid’ during the execution of a method, but must return to true at the end of it. 

***

## Layered / N-Tier Architecture Pattern
**Application components are organized into horizontal layers, each one responsible for individual processes within the infrastructure of an application, dealing with the logic pertaining to its own layer only, and only interacting with the layers directly above and below it.**
* This is the most traditional software development method.
* Layered architecture is meant to be self-independent, meaning that all the components are connected but not dependent upon each other.
* Most layered architectures are composed of 4-5 standard layers, however smaller applications may have as little as 3 (Presentation, Business, Data Access Layers), and larger applications may have more than 5:

> 1. Presentation / UI Layer: Handles user interactions with the software and is the most visible layer. 

> 2. Application Layer: Handles the main programs of the application, which include code definitions and the most basic functions.

> > > This layer is used to implement specific coordination logic that doesn’t align with neither the presentation not the business layer.

> 3. Business / Domain Layer: Handles the business logic of the application, which are the rules that control how the system runs based on the organization’s guidelines.
> > > This layer determines the behavior of the entire application, i.e once an action is finished, it tells the application what to do next. 

> 4. Persistence / Data Access Layer: Protects and provides access to the Database layer, and provides a set of codes that allow certain database manipulations, i.e connections and SQL statements.
> > > Handles object-relational mapping.

> 5. Database Layer: Stores the system’s data, indexes, and tables. 
> > > Searches, inserts, updates, and deletes occur here.
