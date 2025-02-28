# Access Modifiers (Public, Private, Protected)
## Definition

Access Modifiers (Access Specifiers) are keywords that are used in OOP (object-oriented programming) in order to specify the accessibility of the methods, classes, constructors, and other members of the class. Access Modifier is not a concept but rather keywords that are used in programs. Public is the most permissive access modifier, allowing any class to access a member. Private is the most restrictive access modifier, only allowing a member to be accessed within its own class. Protected allows a member to be accessed within its own package and by subclasses.

## Examples

# Final Classes and Methods
## Definition
A Final class is a class that cannot be subclassed, meaning no new class can inherit from it, and a final method is a method within a class that cannot be overridden by subclasses, essentially locking its behavior and preventing modification in derived classes; both are declared using the final keyword to enforce this restriction. 

## Examples

# Friends (C++ Specific)
## Definition

A friend refers to a function or another class that is granted special access to the private and protected members of a class, allowing it to directly manipulate those members even though it is not technically part of the class itself; this access is declared using the friend keyword within the class definition, essentially creating a close relationship between the class and the "friend" function or class, enabling more direct interaction with its data.

## Examples

# Namespace and Scope in OOP
## Definition
A namespace is a collection of unique names used to identify objects within a program, acting as a logical grouping to prevent naming conflicts, while scope defines the region of code where a specific name (from a namespace) is accessible and can be used, essentially determining the visibility of variables and functions within a program. 

## Examples

# Resources & References
[toppr: Access Modifiers](https://www.toppr.com/guides/computer-science/introduction-to-c/data-types-variables-and-constants/access-modifiers/#:~:text=Access%20Modifiers%20(Access%20Specifiers)%20are,that%20are%20used%20in%20programs.)

[GeeksforGeeks: Final](https://www.geeksforgeeks.org/final-keyword-in-java/)

[Learn Microsoft: Friends](https://learn.microsoft.com/en-us/cpp/cpp/friend-cpp?view=msvc-170)

[Learn Microsoft: Namespace](https://learn.microsoft.com/en-us/cpp/cpp/namespaces-cpp?view=msvc-170)