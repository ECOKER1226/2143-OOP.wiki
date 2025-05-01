# Object Relationships (Association, Aggregation, Composition)
## Definition

Object relationships define how classes and objects interact and depend on each other. These relationships are essential for building robust, maintainable, and scalable software. Association is the broadest type of relationship, indicating a connection or link between objects. It implies that objects can exist independently and interact without one owning or controlling the other. Aggregation is a specific form of association where one object (the whole) contains (has-a) collection of other objects (the parts). Importantly, the parts can still exist independently of the whole. Composition is a strong form of aggregation, where the whole owns the parts, and the parts cannot exist without the whole. The parts are entirely dependent on the whole for their existence.

## Examples

# Composition vs Aggregation
## Definition

Composition is a stronger form of aggregation, meaning that when a whole object is destroyed, its part objects are also destroyed, whereas in aggregation, the part objects can exist independently of the whole object; essentially, composition signifies a more tightly coupled part-of relationship, while aggregation represents a looser has-a relationship between objects.

## Examples

# Delegation
## Definition

Delegation refers to one object (the delegator) forwarding a method call to another object (the delegate) to handle the responsibility. This allows the delegator to reuse the functionality of the delegate without having to inherit from it. Delegation is a design pattern that promotes code reuse and flexibility by enabling objects to rely on other objects to perform specific tasks.

## Examples

# Cohesion and Coupling
## Definition

Cohesion refers to the degree to which elements within a module or class are related and focused on a single, well-defined purpose. Coupling, on the other hand, refers to the degree of interdependence between different modules or classes.

## Examples

# Encapsulation vs Information Hiding
## Definition

Encapsulation refers to the practice of bundling data and methods together within a class, while information hiding is the concept of restricting direct access to certain data within an object, essentially hiding implementation details and only exposing necessary functionalities to the outside world, allowing for changes to internal code without affecting how the object is used by other parts of the program.

## Examples

# Separation of Concerns (SoC)
## Definition

Separation of Concerns (SoC) is a design principle that emphasizes separating different functionalities or responsibilities into distinct and independent modules or components. This helps to make code more modular, maintainable, and easier to understand.

## Examples

# Dependency Injection
## Definition

Dependency injection is a design pattern that promotes loose coupling by allowing classes to receive their dependencies from an external source rather than creating them internally. This improves modularity, testability, and maintainability by decoupling objects from their specific implementations.

## Examples

# Message Passing
## Definition

Message passing refers to the way objects interact and communicate with each other by sending and receiving messages. These messages, often in the form of method calls, trigger specific actions or modifications within the recipient object. Essentially, it's a mechanism for objects to request services from other objects, leading to the exchange of information and the execution of actions.

# Examples

# Mixin Classes
## Definition

Mixin classes are special classes that provide functionality to other classes, but are not meant to be instantiated on their own. They are typically used for code reuse and to avoid the complexities of multiple inheritance. Mixins offer a way to include methods and properties from one class into another without inheriting from it, acting as a "partial" class.

# Examples

# Type Hinting and Type Safety in OOP
## Definition

Type hinting involves adding explicit annotations to your code to specify the expected data types of variables, function parameters, and return values. Type safety refers to the degree to which a programming language prevents type errors – situations where operations are performed on incompatible data types, leading to unexpected behavior.

# Examples

# Resources & References
[GeeksforGeeks: Composition vs Aggregation](https://www.geeksforgeeks.org/association-composition-aggregation-java/)

[GeeksforGeeks: Delegation](https://www.geeksforgeeks.org/object-delegation-in-cpp/)

[GeeksforGeeks: Cohesion and Coupling](https://www.geeksforgeeks.org/software-engineering-coupling-and-cohesion/)

[Simplilearn: Encapsulation vs Information Hiding](https://www.simplilearn.com/tutorials/cpp-tutorial/data-hiding-in-cpp#:~:text=The%20main%20difference%20between%20data,hiding%20is%20considered%20data%20encapsulation.)

[GeeksforGeeks: Separation of Concerns (SoC)](https://www.geeksforgeeks.org/separation-of-concerns-soc/)

[TechTarget: Dependency Injection](https://www.techtarget.com/searchapparchitecture/definition/dependency-injection#:~:text=Dependency%20injection%20is%20a%20technique,carry%20out%20its%20intended%20function.)

[GeeksforGeeks: Message Passing](https://www.geeksforgeeks.org/message-passing-in-java/)

[Dagster: Type Hinting](https://dagster.io/blog/python-type-hinting)