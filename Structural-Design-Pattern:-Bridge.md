**Splits a large class (or a set of closely related classes) into 2 independent hierarchies.**


***
* The 2 hierarchies are an abstraction and an implementation hierarchy. 
* The issue with class inheritance is that adding a new subclass with its own hierarchy may exponentially grow the object tree (a new subclass = a new variation for each object).
* The bridge design pattern changes the way that subclasses (with their own hierarchy) are added; rather than being added as a subclass to a class, it is defined as a separate class.
> * Then, the original parent class, which is now just another class, will contain a reference field pointing to one of the separate class’ objects. 
> * This reference field is the ‘bridge’ between the 2 classes.
> * Now, adding elements to the separate class’ hierarchy won’t exponentially expand that of the original class.
* The Abstraction (Interface) layer: A high-level appearance and control layer for a given entity. 
> * This layer should not do any actual work besides delegating it to the Implementation (Platform) layer.
* The Implementation (Platform) layer. A low-level layer that actually carries out processes. 
* Note: Not the same as abstraction or implementation in the context of classes.
> * The abstraction layer may be a GUI, for example, and the implementation layer may be an underlying OS code (API) that the GUI calls in response to user interactions. 
* Applications that follow this design pattern can be extended in 2 independent directions:
> 1. Having different GUIs (i.e 1 for users, 1 for admins) → Abstraction layer.
> 2. Supporting different APIs (i.e able to launch the app under different OSs such as Windows, Linux, and macOS) → Implementation layer.
* Not implementing this design pattern would mean that the application would be full of conditionals to handle the different GUIs and support different APIs.
> * This approach complexifies maintenance and changes as all the code is in one large layer.
> * The code could be organized into classes according to the GUI or the platform, but this would not make it easily extendable. Adding a new GUI or API would require creating more classes.
> * Having the code in smaller, independent layers facilitates maintenance and changes. 
* The abstraction layer is completely decoupled from the implementation layer, as long as the classes within the implementation layer have a common interface.
> * This way, GUI classes can be changed without having to modify the API-related classes, and adding APIs only requires creating another subclass in the implementation hierarchy. 


***
## Elements
* The Abstraction: The class that provides a control logic, directing requests to the appropriate implementation layer (subclass) object in order to carry out the actual low-level work. 
* The Implementation: The interface that declares the common interface for all concrete implementations (i.e classes). 
> * The implementation interface has a set of methods that are the only way the abstraction layer may communicate with concrete implementation objects. 
> * The abstraction layer may list the same methods as the implementation interface.
* The Concrete Implementations: Implementations of the implementation interface that contain specific code.
* The Refined Abstractions: Optional, but a variation(s) of the abstraction class that also works with an implementation interface. 
* The Client: The code that communicates with the abstraction, but is also responsible for linking the abstraction class object with one of the concrete implementation objects. 


***
## Implementation Steps
1. Identify the orthogonal dimensions in the current code’s classes
> * Orthogonal: Refers to things that are completely independent of, and do not rely on, each other; things which you can change with no impacts elsewhere. 
> * The dimensions may be abstraction (interface)/ implementation, domain / infrastructure, front-end / back-end, etc.
2. Identify what operations the client needs, and define them in the base abstraction class.
3. Identify what operations are commonly available for all the implementation layer’s classes. 
> * From those operations, in the implementation interface declare the ones that the abstraction class needs access to. 
4. Create the desired concrete implementation classes in the implementation layer, ensuring that they all follow the implementation interface.
5. Within the abstraction class, add a reference field for the implementation layer’s type (concrete implementation).
> * The abstraction will delegate most of the actual work to the object of this type.
6. If there are several variants of the high-level logic, create abstractions for each variant by extending the base abstraction class
7. The client code should pass an implementation object to the abstraction object’s constructor to associate the 2 layers. 
> * After this step, the client can forget about the implementation object, and work exclusively with the abstraction object.



***
## Best Use Cases
* When it would be beneficial to to divide and organize a monolithic class that has several variants of the same functionality.
> * The bigger a class becomes, the harder it is to understand, maintain, and make changes to.
> * Splitting the monolithic class into 2 independent layers with their own hierarchies reduces coupling and simplifies the code.
* When you need to be able to switch implementations at runtime.
> * The bridge design pattern allows the implementation object inside the abstraction class to be replaceable (by assigning it a different value).


***
## Pros and Cons
### Pros
* Facilitates the creation of platform independent classes and applications.
* The client code works with high-level abstractions, and the implementation level’s details aren’t exposed.
* Follows the Open / Closed principle, as new abstractions and implementation can be added independently from each other.
* Follows the Single Responsibility Principle, as high-level logic is encapsulated in the abstraction layer, and low-level details in the implementation layer.
### Cons
* The code may become (more) complicated.