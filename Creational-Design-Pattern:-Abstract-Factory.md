**Produces a family of related objects without specifying their concrete classes.**
* Declares interfaces for each distinct product of a product family, which all variants can implement.
* The abstract factory itself is an interface with a set of methods to create all the abstract products within a product family, each returning the abstract product type.
* For the variants of each product, a concrete factory is created based on the abstract factory interface.
* Concrete factory is a class that implements the abstract factory interface, and provides a set of methods to create each abstract product from the product family, each having the same variant / set of characteristics. 
> * Concrete product: An implementation of an abstract product. 
> * Concrete factories instantiate concrete products, but the product creation methods must return the abstract product. 
> > * This is so that the client code does not get coupled to a specific variant of the given product.
* The client code should not be concerned by the concrete product (product of a given variety) that it receives; products of the same type should have identical behaviors across varieties - and be perfectly interchangeable. 
> * The client code works with the objects (instantiated concrete products) via the abstract factory interface. 
* This should be used when the code handles various families of related products.
> * This design pattern helps to avoid becoming dependent upon the concrete classes of the products, and allows the code to be extensible and flexible if products need to be added, removed, or modified. 
> * Each class should only be responsible for one thing, so if a single class is dealing with multiple product types, then its factory methods should be refactored into its own factory or abstract factory class.

***
## Implementation Steps
1. Create a list of product types and product variants.
2. Declare abstract product interfaces for all product types. 
3. Create the abstract factory interface with a set of creation methods for all the abstract products.
4. Create a set of concrete factory classes, one for each product variant. 
5. For each product within that variant, make a concrete product class that implements the abstract product type. 
6. To create an object (an implementation of one of the concrete products) instantiate one of the concrete factory classes. 
> * This factory object should be available within whatever class needs to construct a product.
> * Whenever an object is needed, call the appropriate creation method on the factory object. 

***
## Pros and Cons
### Pros
* Products from the factory should always be compatible.
* Avoids tight coupling between client code and concrete products.
* Follows the Single Responsibility Principle, as the product creation code is organized or refactored into one place.
* Follows the Open / Closed principle, as new variants can be added without breaking the pre-existing client code. 

### Cons
* May render the code more complicated than necessary due to the addition of new interfaces and classes. 