# Classes & Objects
## Definition

A class is a blueprint or template that defines the structure and behavior of an object, essentially outlining the properties (variables) and actions (methods) that objects of that class will have, allowing you to create multiple similar objects with consistent characteristics by instantiating the class; essentially, a class acts like a design plan for creating objects with specific features and functionalities.

An object is a fundamental building block that represents a real-world entity with specific characteristics (data, attributes) and behaviors (methods, functions), allowing it to perform actions and interact with other objects within a program; essentially, it's a self-contained unit combining data and functionality, acting as a blueprint for how something can behave in a system.

## Examples

**Book Class**
```
class Book {
private:
    float price;
    int pages;
    int year;
    string author;
    string isbn;
    string title;
public:
    // Constructors
    // Usage showed multiple constructors with differing values, I'm implementing only two:
    Book();
    Book(float , int , int , string ,string, string);

    // Getters and Setters
    float getPrice();
    int getPages();
    int getYear();
    string getAuthor();
    string getISBN();
    string getTitle();
    void setPrice(float);
    void setPages(int);
    void setYear(int);
    void setAuthor(string);
    void setISBN(string);
    void setTitle(string);
};
```

**Point3D Class**
```
class Point3D {
private:
    double x;
    double y;
    double z;
    string color;
public:
    // Constructors
    // again we only provided 2 constructors the default and then one for all values
    Point3D();
    Point3D(double , double , double ,string);

    // Getters and Setters
    // These methods are always necessary unless explicit instructions say to forget them.
    double getX();
    double getY();
    double getZ();
    string getColor();
    void setX(double);
    void setY(double);
    void setZ(double);
    void setColor(string);
    // Methods gleaned from usage
    void move2D(double, double);
    void moveUp(double);
};

// Add two points together by adding each double data member.

Point3D operator+(Point3D &rhs){
    Point3D temp;
    temp.x = x + rhs.x;
    temp.y = y + rhs.y;
    temp.z = z + rhs.z;
    return temp;
}

// P1 = P1 + P3;
```

**Movie Class**
```
class Movie {
private:
    bool franchise;
    bool trilogy;
    int duration; // Duration in minutes
    int year;
    int budget;
    string director;
    string title;

public:
    // Constructors
    // There were multiple constructor signatures in the usage, but implementing these two
    Movie();
    Movie(string , string , int , int);
    Movie(string,string);


    // Getters and Setters
    bool getFranchise();
    bool getTrilogy();
    int getDuration();
    int getYear();
    int getBudget();
    string getDirector();
    string getTitle();
    // Add setters below (I'm not typing them :)
};
```

# Instance Variables
## Definition

An instance variable is a variable that is specific to each object of a class. Instance variables are created when a class is defined. Each object has its own copy of the instance variables. Instance variables are private to each instance. Instance variables represent the state of an object. Instance variables can have different values for different instances of the class.

## Examples

# Member Variables
## Definition

A member variable refers to a variable declared within a class, meaning it is associated with each object created from that class and stores data specific to that individual object; essentially, it's an attribute that holds data unique to each instance of the class, accessible by the class's methods to manipulate and retrieve information.

## Examples

# Class Variables
## Definition

A class variable refers to attributes that are simply variables of a class. They can be used like any other variable in that they are set when the class is created and can be updated by either method within the class or elsewhere in the main part of the program. These variables are shared among all instances of the class, and changing this variable will affect all instances of the class.

## Examples

# Methods
## Definition

A method is the equivalent of a function in object-oriented programming. A noun is to a verb what a variable is to a method — the methods are the actions that perform operations on a variable. A method accepts parameters as arguments, manipulates these, and then produces an output when the method is called on an object. Methods are similar to functions, but methods are also classified according to their purpose in the class design. In classes, variables are called attributes, so methods often operate on attributes.

## Examples

# Static Methods and Variables
## Definition

A static method is a method that belongs to a class itself, rather than to an individual object of that class, meaning it can be called directly using the class name without creating an instance while a static variable is a variable that is shared by all instances of a class, meaning there's only one copy of that variable regardless of how many objects are created from the class; both are accessed using the class name, not an object reference.

## Examples

# Constructors & Destructors
## Definition

A constructor is a special method that is automatically called when a new object of a class is created, allowing for initialization of the object's attributes, while a destructor is another special method that is automatically invoked when an object is destroyed, typically used to perform clean-up tasks like releasing memory before the object is removed from memory.

## Examples

# Polymorphism
## Definition

Polymorphism refers to changing the behavior of a class by overloading or overriding methods from a class higher in the hierarchy to change the behavior of that higher class. Basically this means we can alter the behavior or adapt the behavior of a data type based on the context in which its used.

## Examples

<img src="https://media.geeksforgeeks.org/wp-content/uploads/20200703160531/Polymorphism-in-CPP.png" width="480">

# Inheritance
## Definition

Inheritance refers to defining a set of classes in a hierarchical manner so that as we move down the hierarchy the classes below can re-use the data and methods from the classes above. And by adding or changing things in a small way we can quickly change the behavior of a lower class without lots of effort or code.

## Examples

<img src="https://media.geeksforgeeks.org/wp-content/uploads/inheritance2.png" width="480">

# Encapsulation
## Definition

Encapsulation refers to the packaging of data and methods together in the same construct which allows us to hide some of the inner goings on from the world.

## Examples

<img src="https://media.geeksforgeeks.org/wp-content/uploads/20221207132325/ecapsulation_in_cpp.png" width="480">

# Overloading
## Definition

Overloading refers to the ability to define multiple methods with the same name within a class, but with different parameter lists (number or type of arguments), allowing the same method name to perform different operations depending on the input provided; essentially, it's a way to create flexibility by using the same method name for similar operations with varying parameters. 

## Examples

# Method Overloading
## Definition

Method overloading refers to the ability to define multiple methods with the same name within a class, but with different parameter lists (number or types of arguments), allowing the same method name to perform different operations depending on the input data provided; essentially, it's a way to create multiple versions of a method with distinct signatures, enabling flexibility in how the method is used. 

## Examples

# Operator Overloading
## Definition

Operator overloading is a feature that allows the same operator symbol to be used for multiple operations. It's a type of polymorphism, which means that different operators can have different implementations depending on their arguments. 

## Examples

# Multiple Inheritance
## Definition

Multiple inheritance allows a class to inherit from multiple parent classes, thus inheriting properties and behaviors from all of them. This contrasts with single inheritance, where a class can only inherit from one parent. While powerful, multiple inheritance can introduce complexities, particularly regarding ambiguity when multiple parent classes have methods with the same name. The diamond problem The diamond problem occurs when two superclasses of a class have a common base class. For example, in the following diagram, the TA class gets two copies of all attributes of Person class, this causes ambiguities.

## Examples

<img src="https://media.geeksforgeeks.org/wp-content/uploads/diamondproblem.png" width="480">

# Abstract Classes and Methods
## Definition

Abstract classes and methods are used to define general blueprints for other classes. An abstract class cannot be instantiated directly, but it can be extended by other classes, which must provide concrete implementations for its abstract methods. Abstract methods, on the other hand, are declared within abstract classes without any implementation details, forcing subclasses to provide their own concrete implementations.

## Examples

# Interfaces
## Definition

An interface is a contract that defines a set of methods that a class must implement. It specifies what a class should do, without specifying how it should do it, promoting flexibility and loose coupling.

## Examples

# Virtual Functions (V-Table and Dynamic Dispatch)
## Definition

Virtual functions and dynamic dispatch are key features in object-oriented programming that enable runtime polymorphism. This mechanism allows a program to call the correct version of an overridden function in a hierarchy of classes, even when the object is referenced through a base class pointer or reference. The virtual function table (vtable) and dynamic dispatch are the mechanisms that implement this behavior.

## Examples

# Resources & References
[Brilliant: Classes](https://brilliant.org/wiki/classes-oop/#:~:text=In%20object%2Doriented%20programming%2C%20a%20class%20is%20a,defines%20a%20nature%20of%20a%20future%20object.)

[Brilliant: Methods](https://brilliant.org/wiki/methods-oop/)

[GeeksforGeeks: Polymorphism, Inheritance, Encapsulation](https://www.geeksforgeeks.org/understanding-encapsulation-inheritance-polymorphism-abstraction-in-oops/)

[GeeksforGeeks: Polymorphism](https://www.geeksforgeeks.org/cpp-polymorphism/)

[GeeksforGeeks: Inheritance](https://www.geeksforgeeks.org/what-is-inheritance-1/)

[GeeksforGeeks: Encapsulation](https://www.geeksforgeeks.org/encapsulation-in-cpp/)

[Pluralsight: Overloading](https://www.pluralsight.com/resources/blog/guides/overload-methods-invoking-overload-methods-csharp#:~:text=overloading%20in%20C%23.-,Overloading,of%20arguments%20is%20method%20overloading.)

[GeeksforGeeks: Multiple Inheritance](https://www.geeksforgeeks.org/multiple-inheritance-in-c/)

[GeeksforGeeks: Abstract Classes and Methods](https://www.geeksforgeeks.org/abstract-classes-in-java/)

[GeeksforGeeks: Interfaces](https://www.geeksforgeeks.org/interfaces-in-java/)