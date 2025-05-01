# Duck Typing
## Definition

Duck typing means that an object's type is determined by its methods and properties, rather than its class or inheritance hierarchy. In essence, if an object "walks like a duck and quacks like a duck," it's treated as a duck, regardless of its actual class. This approach allows for more flexible and reusable code, as different objects can be used interchangeably as long as they provide the required interface.

## Examples

# Prototype Pattern
## Definition

The Prototype Pattern is a creational design pattern that allows you to create new objects by cloning existing ones, rather than creating them from scratch. This is particularly useful when object creation is costly or complex.

## Examples

# Singleton vs Static Class
## Definition

A static class and a singleton are distinct ways of ensuring that a class has only one instance. A static class is a class where all members (methods and variables) are declared as static, meaning they belong to the class itself rather than an instance of the class. A singleton, on the other hand, is a design pattern that guarantees a single instance of a class and provides a global point of access to that instance.

## Examples

# Factory Method Pattern
## Definition

The Factory Method Pattern is a creational design pattern that defines an interface for creating an object, but lets subclasses decide which class to instantiate. It encapsulates object creation logic, promoting loose coupling and adhering to the Open/Closed Principle. Instead of directly instantiating objects using the new operator, the Factory Method pattern uses a method to delegate the object creation to subclasses.

## Examples

# Resources & References
[Real Python: Duck Typing](https://realpython.com/duck-typing-python/#:~:text=You'll%20find%20different%20forms,also%20known%20as%20their%20interface.)

[GeeksforGeeks: Prototype Pattern](https://www.geeksforgeeks.org/prototype-design-pattern/)

[GeeksforGeeks: Singleton vs Static Class](https://www.geeksforgeeks.org/difference-between-singleton-pattern-and-static-class-in-java/)

[GeeksforGeeks: Factory Method Pattern](https://www.geeksforgeeks.org/factory-method-for-designing-pattern/)