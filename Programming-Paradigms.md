# Programming paradigms
**Philosophies about how code should (could) be conceptualized and structured.**

**Programming languages may support one or more paradigms.**

## Imperative
**How a program is carried out**
* Defines a specific set of instructions for the program to follow.
* Controls the flow of the program.
* Runs slower, and is longer and harder to read.
* Example: Creating a for loop and specifying each step, not using built-in language tools:

`	numList = [1, 2, 3, 4, 5];`
	`total = 0;`
	`for (item in numList):`
		`total += item`
	`print(total) `
***

## Declarative
**What a program does**
* Code is organized around its desired result rather than how to achieve the desired result, i.e using built-in python methods rather than hand-writing code.
* Tells the program what you want to be done, and only describes the logic.
* Runs more quickly, and is shorter and easier to read.
* Example: Creating a for loop and leveraging built-in language tools:

`numList = [1, 2, 3, 4, 5];`
	`total = sum(numList)`
	`print(total)`

***

## Procedural
**Program as sequential steps**
* Code is organized as sequential steps to perform a task, and is best used for data analysis and scripts.
* Uses functions, loops, local, and global variables.
* Very simple and easy to see control flow.
* NOT FUNCTIONAL PROGRAMMING because this paradigm still follows a list of instructions (a procedure).
* Example: Creating a function, then using it to carry out a task:

`static int CalculateTotal(int[ ] nums) {`
	`int num_count = nums.length();`
	`int total = 0;`
	`for (int i = 0; i < num_count; i++) {`
		`total += num_count[i]`
`}`
`} `

`public static void Main() {`
	`int[ ] nums = {1, 2, 3, 4, 5 }`
	`total = CalculateTotal(nums)`
	`console.log(total);`
`}`
***

## Functional Programming (FP)
**Program as small functions**
* Code is built around small functions, avoiding states and mutable (changeable) data, and is similar to mathematical equations.
* Data is immutable, meaning that once it’s created, it cannot be changed. New data structures are created rather than modifying existing ones (i.e no i++).
* First-class functions: Functions that are treated like variables, meaning that they can be passed as arguments to other functions, returned from other functions, or assigned as a value to variables.
* Higher-order functions: Functions that take other functions as arguments, or return other functions as variables.
* Function composition: Creating a new function to carry out complex operations by combining 2 or more simpler functions.
* Declarative.
* Utilizes recursion: 
* Emphasizes the use of pure functions to solve problems:
> * Always produce the same output for the same input.
> * Has no side effects (i.e does not access or modify anything outside of the function / arguments given).
> * Should have at least one parameter (otherwise it's just a constant).
> * Always returns something.
> * Examples: (js) .filter(), .map(), .reduce() (these are also higher order functions)
* Example: Creating a function to solve a problem:

> 	public static void Main() {
> 		const int total = 10;
> 		int[ ] numbers = {1, 2, 3, 4, 5}
> console.log(CalculateTotal(numbers, 0, 0)) 
> 	}

> 	static void CalculateTotal(int[] numbers, int i, int total) {
> 		if (i >= numbers.length) {
> 			Return total;
> 		}
> 		Return CalculateTotal(numbers, i + 1, total + numbers[i])
> }
***

## Object Oriented Programming (OOP)
**Code is organized as a collection of classes and objects**
* Code is organized as a collection of classes and objects that interact with each other.
* Promotes modularity, code reusability, and abstraction.
* Class: A user defined data-type that is the blueprint for an object, encapsulating attributes and methods.
> When a class is defined, it only has a description, not concrete data.
* Object: An instance of a class with specifically defined data.
* Method: A behavior of the object (functions).
* Attribute: A characteristic of the object (variable).
* State: The data stored within / the value of the attribute.
* Example: Creating an object to represent a list of numbers
> 	class NumberList {
> 		public int[] numbers;
> 		public void printTotal() {
> 			console.log(sum(numbers))
> 		}
> }

> public static void Main()  {
> 	NumberList numList = new();
> 	numList.numbers = [1, 2, 3, 4, 5];
> 	numList.printTotal();
> }

### The 4 pillars of OOP
**1. Encapsulation**
* Binds data together and controls direct access to it via access modifiers and getter / setter methods:
> * Access modifiers: 
> * Getter / setter : 
* Requests must be made to the entity that manages it in order to access the encapsulated data. 
* Is advantageous because it makes data safer and more reliable, provides more control over how data is accessed and modified, and facilitates maintenance and debugging.

**2. Abstraction**
* Hides the complexity of a process and only shows the necessary details to the user through simplified classes.
* It is advantageous because it makes projects easier to handle by organizing them into smaller, more manageable parts.

**3. Inheritance**
* Allows classes to inherit features of other classes.
* Is used to classify objects according to common characteristics and behaviors / actions.
* Additional unique characteristics and behaviors / actions can be added to the inheriting object.

**4. Polymorphism**
* Repeated methods whose actions change depending on the object or variable(s) passed. 
* Method overriding: The act of writing the same method signature from a parent class, while adjusting the behavior as needed in a child class. 
> * Method signature: the data type(s) that the method accepts as parameters and returns - it has NOTHING to do with the method names!!
* Method overloading: The act of writing methods with the same name, but take different parameters and (most likely) do different things. This could be done by having duplicates within a child class or duplicating a parent method within the child class. 
* Poly → many, morph → form, polymorphism → many forms.