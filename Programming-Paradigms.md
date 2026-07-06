# Programming paradigms: philosophies about how code should (could) be conceptualized and structured

**Benefits of knowing programming paradigms** : Knowing different programming paradigms develops problem solving skills, and helps to write code that is easier to understand, maintain, and collaborate on. 

## **Object Oriented Programming:** 
**Code is organized as a collection of objects that interact with each other**
* Class: a blueprint for objects that outlines their possible states and behaviors
* Object: An instance of a class
* State: an attribute - the data stored within the object, written as a variable, thought of as a characteristic
* Behavior: a method - actions that the object can perform, written as a function
* Difference between a method and a function: Functions can be called independently, whereas methods are functions that belong to a class or object
* [example code](https://github.com/owens-madison/SoftwareDesignAndArchitecture/blob/091e795640a244d3c40b2820fa5de4bc8d425e0f/ProgrammingParadigms/ObjectOriented.py)

## **Functional Programming:** 
**Code is built around small functions, avoiding states and mutable (changeable) data.**
* Pure functions: Functions that always produce the same output for the same input, don’t modify any external states or data, and have no side effects
* First-class functions: Functions that are treated like variables, meaning that they can be passed as arguments to other functions, returned from other functions, or assigned as a value to variables
* Higher-order functions: Functions that take other functions as arguments, or return other functions as variables
* Immutability: Data is immutable, meaning that once it’s created, it cannot be changed. New data structures are created rather than modifying existing ones. 
* Function composition: Creating a new function to carry out complex operations by combining 2 or more simpler functions

## **Procedural programming:**
**Code is organized as sequential steps to perform a task, best used for data analysis and scripts**

## **Declarative programming:**
**Code is organized around its desired result rather than how to achieve the desired result, i.e using built-in python methods to get even numbers from a list rather than writing code to filter the list.**
