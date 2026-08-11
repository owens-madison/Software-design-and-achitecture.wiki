**Clean Code is code that is easily readable by other developers, and is important for facilitating maintenance, modifications, and adding features.**

##  1.   Follow naming conventions 
* Have a set of rules for naming variables - i.e prefixing them with their data type.
* Variable names are nouns, function / method names are verbs, booleans should be ‘positive states of action’ - i.e isValid, isLoading, etc.
* Don’t mix naming cases (PascalCase, camelCase, kebab-case, snake_case), unless it’s between files and classes (i.e PascalCase) and variables and functions (i.e camelCase).
* Use singular names as much as possible - i.e itemList instead of items.

##  2. Indicate variable scopes
* Indicate whether variables are private, protected, public, constant, etc - i.e prefixing their names with a certain character or writing them in all caps.

##  3. Use meaningful names
* Name variables, functions, classes, components, etc so that it is clear what they are / what they do - i.e don’t just use a letter for a variable.
* It’s okay to use long names as long as they’re descriptive.

## 4. Add comments to code
* Explain what a complex function does and / or the problem it was aiming to solve. Beyond helping others understand the code, it may help find a better solution later on.

## 5. Automate when possible
* If duplicate code can be automated, then do it - i.e generating and instantiating multiple variables one by one rather than creating a function to do so.

## 6. Declare ‘i’ outside of subsequent loops
* If there are 2 or more for loops one after the other, for example, declare ‘i’ outside of the first so that it is clear and can be reused by all the loops.

## 7. Store variables at the top and group them
* Variables should be declared at the beginning of the file, and arranged in some logical way - i.e grouping them by object.
* Variables that are only used for a few lines of code, however, should be positioned lower / more ‘local’ to the functions that will use them.
* Use function arguments and return values rather than global variables when passing data between different parts of the code.

## 8. Keep functions focused
* The function should do what its name implies. If it does more than that, then consider separating the excess into its own function.
* Utilise pure functions when possible.

## 9. Leverage classes
* If there are a lot of related functions in one place, consider organizing them into a separate dedicated class.

## 10. Format code consistently 
* Reading the code should feel like reading a newspaper (Newspaper Metaphor) - i.e the title of the file, key concepts, and algorithms should be easily found at the top of the source code.
* Functions and variables used for smaller and more specific tasks should be placed further down.
* Vertical and horizontal formatting concepts:
* > Vertical Density: Lines of code that have tightly connected purposes should be kept together.
* > Vertical Openness Between concepts: a blank line should be placed between blocks of code representing a concept or thought.
* > Vertical Distance: Correlated concepts should be kept close together, and variable declarations should be kept as close to possible to where they are used.
* > Vertical Ordering: The code should be ordered according to its dependencies - i.e if a high-level function calls a low(er)-level function, the high level function should be positioned first.
* > Line Length: Aim to not go over 120 characters per line, and having to scroll to read the rest of the line.
* > Whitespace: Strongly connected things (i.e function names and their arguments) should not be separated by a whitespace, whereas things like assignment operators should be.
* > Indentation: Utilize indentation to indicate dependencies and scope within the code, as well as to improve readability.

## 11. Minimize cyclomatic complexity
* Cyclomatic complexity: the number of linearly independent paths throughout a given code.
* > Linearly independent path: a flow (path) created from a decision point (i.e if, for, while, case).
* The higher the cyclomatic complexity (the number of decision points within a function or block of code), the higher the number of possible execution paths, making the code harder to understand, test, and maintain.
* Use the ternary operator (?) instead of if-else statements to streamline code.

## 12. Prioritize Happy Path (flow) Coding
* Write the code as if no errors will ever happen, then safeguard with inverted ifs (if (!desiredCase) …
* This approach minimizes cyclomatic complexity, prevents duplicated code and unnecessary nesting, and makes the code more readable.

## 13. Avoid passing nulls
* Passing nulls can lead to unexpected errors. To avoid this, 
* > Use the Maybe or Optional type, which can indicate that a variable has no value while preventing null reference exceptions. 
* > Provide a default value for function arguments.
* Use the Null Object design pattern to replace null values with a defined object with defined behavior.
* Use the assert function if you always assume that a valid value will be given, and you want the program to stop if it’s null. An if else statement would mean that you expect the value to possibly be null, and want to handle it and continue the program.

## 14. Avoid passing booleans or using flags
* Passing booleans may readability.
* > How does one know what ‘true’ or ‘false’ represents? 
* > Even if the boolean is stored in a named variable, how would you know the value of the variable (i.e isInProgress) at the call of the function?
* > Named boolean variables may not give enough context for when the value is false (i.e isInProgress means something is in progress when true, but when it's false does that mean that it never started or that it’s finished?).
* Booleans limit to only 2 possible options, which is a hindrance if you want to add more in the future.

## 15. Keep framework code distant
* Use an abstraction layer to separate the application and framework code, so that the application code is not dependent upon the specifics of a given framework.
* Keep the application and the framework code in separate projects / repositories.
* Inject dependencies to avoid having to instantiate framework objects.
* Avoid using framework-specific libraries or classes.

## 16. Use the best construct
* Use the most appropriate construct for the given problem, - i.e a for loop instead of a while loop when iterating over an array.