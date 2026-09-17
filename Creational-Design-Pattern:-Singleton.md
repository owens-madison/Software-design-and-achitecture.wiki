**Ensures that a class only has one instance, while providing a global access point to said instance.**
* This design pattern is impossible to implement when using non-private constructors, since constructor calls always return a new object.
* When implementing this design pattern, 
> 1. The default constructor class must be private in order to prevent other objects from using the ‘new’ operator within the singleton class
> 1. A static creation method must be within the singleton class, acting as the constructor
* The method will call the private constructor to create the sole instance of the object and save it in a static field. 
* If the instance has already been created, then it will return the object. 
* The code should be able to access the static method within the singleton class. 
* This design pattern should be implemented when a class in the program / code should only have 1 instance available to everyone, such as a single database shared by different parts of the program, for example. 
* This design pattern disables all other ways to create objects of a given class outside of the special static method.

***
## Implementation Steps
1. Add a private static field to the class in order to store the singleton instance.
2. Declare a public static creation method in order to retrieve the singleton instance.
3. Implement ‘lazy implementation’ inside the static method:
The method should create a new object the first time that it’s called, and store that object in the static field.
All subsequent calls should return the instance stored in the static field. 
4. Make the class constructor private; the static class method will be able to call the constructor, but no other objects will be able to. 
5. Instead of calling the class constructor wherever you want to create an instance of that singleton’s class object in the code, call the singleton’s class constructor. 


***
## Pros and Cons
### Pros 
* Ensures that a class only has a single instance.
* Provides a global access point to that single instance.
* The singleton’s object is only initialized when its requested for the 1st time. 

### Cons
* Violates the single responsibility principle as this pattern solves 2 problems at once (ensuring a class has a single instance + providing a global access point to a given instance).
* Requires special treatment in multithread environments to ensure that multiple threads won’t create several singleton objects.