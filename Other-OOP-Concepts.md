# Duck Typing
## Definition

Duck typing means that an object's type is determined by its methods and properties, rather than its class or inheritance hierarchy. In essence, if an object "walks like a duck and quacks like a duck," it's treated as a duck, regardless of its actual class. This approach allows for more flexible and reusable code, as different objects can be used interchangeably as long as they provide the required interface.

# Prototype Pattern
## Definition

The Prototype Pattern is a creational design pattern that allows you to create new objects by cloning existing ones, rather than creating them from scratch. This is particularly useful when object creation is costly or complex.

# Singleton vs Static Class
## Definition

A static class and a singleton are distinct ways of ensuring that a class has only one instance. A static class is a class where all members (methods and variables) are declared as static, meaning they belong to the class itself rather than an instance of the class. A singleton, on the other hand, is a design pattern that guarantees a single instance of a class and provides a global point of access to that instance.

## Examples

<img src="https://media.geeksforgeeks.org/wp-content/uploads/20250411180615892273/cpp-exception-hierarchy.png" width="480">

```
// Java Program to illustrate Difference Between
// Singleton Pattern vs Static Class.

// Here illustrating Singleton Pattern

// Importing input output classes
import java.io.*;

// Class 1
// Helper class
class SingletonEagar {

	// Declaration and definition of variable occur
	// simultaneously
	// Eager initialisation
	private static SingletonEagar instance
		= new SingletonEagar();

	// Private constructor of class 1
	private SingletonEagar() {}

	public static SingletonEagar getInstance()
	{
		return instance;
	}
}

// Class 2
// Helper Class
class Singleton {

	// Lazy declaration and initialisation
	private static Singleton instance;

	// Private constructor of Class 2
	private Singleton() {}

	public static Singleton getInstance()
	{

		// Condition check
		// When instance is null
		// a new object of Singleton class is created
		if (instance == null) {
			instance = new Singleton();
		}

		return instance;
	}
}

// Class 3
// Helper class
class SingletonSynchronizedMethod {

	private static SingletonSynchronizedMethod instance;

	// Private constructor of Class 3
	private SingletonSynchronizedMethod() {}

	public static synchronized SingletonSynchronizedMethod
	getInstance()
	{

		// Condition check
		// When instance is null
		// a new object of Singleton class is created
		if (instance == null) {
			instance = new SingletonSynchronizedMethod();
		}

		return instance;
	}
}

// Class 4
// Helper class
class SingletonSynchronized {

	private static SingletonSynchronized instance;

	// Private constructor of Class 4
	private SingletonSynchronized() {}

	public static SingletonSynchronized getInstance()
	{

		// Again, condition check
		if (instance == null) {

			// synchronized block
			synchronized (SingletonSynchronized.class)
			{

				if (instance == null) {
					instance = new SingletonSynchronized();
				}
			}
		}
		return instance;
	}
}

// Class 5
// Main class (SingletonExample)
public class GFG {

	// Main driver method
	public static void main(String[] args)
	{

		// Creating instance in main() method of class 1
		SingletonEagar instance1
			= SingletonEagar.getInstance();

		// Display message only
		System.out.println(
			instance1
			+ " : Singleton Eager initialisation ");

		// Creating instance in main() method of class 2
		Singleton instance2 = Singleton.getInstance();

		// Display message only
		System.out.println(
			instance2
			+ " : Singleton Lazy initialisation ");

		// Creating instance in main() method of class 4
		SingletonSynchronized instance3
			= SingletonSynchronized.getInstance();

		// Display message only
		System.out.println(instance3
						+ " : Synchronized Singleton");
	}
}
```

# Factory Method Pattern
## Definition

The Factory Method Pattern is a creational design pattern that defines an interface for creating an object, but lets subclasses decide which class to instantiate. It encapsulates object creation logic, promoting loose coupling and adhering to the Open/Closed Principle. Instead of directly instantiating objects using the new operator, the Factory Method pattern uses a method to delegate the object creation to subclasses.

# Resources & References
[Real Python: Duck Typing](https://realpython.com/duck-typing-python/#:~:text=You'll%20find%20different%20forms,also%20known%20as%20their%20interface.)

[GeeksforGeeks: Prototype Pattern](https://www.geeksforgeeks.org/prototype-design-pattern/)

[GeeksforGeeks: Singleton vs Static Class](https://www.geeksforgeeks.org/difference-between-singleton-pattern-and-static-class-in-java/)

[GeeksforGeeks: Factory Method Pattern](https://www.geeksforgeeks.org/factory-method-for-designing-pattern/)