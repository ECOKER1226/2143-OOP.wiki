# Access Modifiers (Public, Private, Protected)
## Definition

Access Modifiers (Access Specifiers) are keywords that are used in order to specify the accessibility of the methods, classes, constructors, and other members of the class. Public is the most permissive access modifier, allowing any class to access a member. Private is the most restrictive access modifier, only allowing a member to be accessed within its own class. Protected allows a member to be accessed within its own package and by subclasses.

# Final Classes and Methods
## Definition
A Final class is a class that cannot be subclassed, meaning no new class can inherit from it, and a final method is a method within a class that cannot be overridden by subclasses, essentially locking its behavior and preventing modification in derived classes; both are declared using the final keyword to enforce this restriction.

## Examples

<img src="https://media.geeksforgeeks.org/wp-content/uploads/20240319123045/FinalkeywordinJava-copy.webp" width="480">

```
public class Geeks {
    public static void main(String[] args) {
        
        // Define a constant variable PI
        final double PI = 3.14159;

        // Print the value of PI
        System.out.println("Value of PI: " + PI);
    }
}
```

# Friends (C++ Specific)
## Definition

A friend refers to a function or another class that is granted special access to the private and protected members of a class, allowing it to directly manipulate those members even though it is not technically part of the class itself; this access is declared using the friend keyword within the class definition, essentially creating a close relationship between the class and the "friend" function or class, enabling more direct interaction with its data.

# Namespace and Scope in OOP
## Definition
A namespace is a collection of unique names used to identify objects within a program, acting as a logical grouping to prevent naming conflicts, while scope defines the region of code where a specific name (from a namespace) is accessible and can be used, essentially determining the visibility of variables and functions within a program. 

# Resources & References
[GeeksforGeeks: Final](https://www.geeksforgeeks.org/final-keyword-in-java/)

[Learn Microsoft: Friends](https://learn.microsoft.com/en-us/cpp/cpp/friend-cpp?view=msvc-170)

[Learn Microsoft: Namespace](https://learn.microsoft.com/en-us/cpp/cpp/namespaces-cpp?view=msvc-170)