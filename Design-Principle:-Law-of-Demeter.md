## AKA Principle of Least Knowledge
**In the pursuit of loose coupling, code should function with the least amount of classes depending on each other.**
* This promotes modularity, as code modification isolates side effects, makes the code more scalable and readable, and minimizes risks. 
* A unit (class) should only have a very limited knowledge of other units (classes) that it has a direct, logical relationship to. 
* Communication should be restricted to the objects that you directly manage:
> > Rather than deeply chaining into an object, or using a third party function to retrieve data or perform a function, create a method or a more accessible way to retrieve that information / perform that action directly within the object (class).
