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

# Resources & References
[GeeksforGeeks: Composition vs Aggregation](https://www.geeksforgeeks.org/association-composition-aggregation-java/)

[GeeksforGeeks: Delegation](https://www.geeksforgeeks.org/object-delegation-in-cpp/)

[GeeksforGeeks: Cohesion and Coupling](https://www.geeksforgeeks.org/software-engineering-coupling-and-cohesion/)

[Simplilearn: Encapsulation vs Information Hiding](https://www.simplilearn.com/tutorials/cpp-tutorial/data-hiding-in-cpp#:~:text=The%20main%20difference%20between%20data,hiding%20is%20considered%20data%20encapsulation.)