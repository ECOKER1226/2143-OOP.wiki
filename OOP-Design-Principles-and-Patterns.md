# Object-Oriented Design Principles
## Definition

Object-Oriented Design (OOD) principles are guidelines that help developers create robust, flexible, and maintainable software systems. They focus on organizing code into interacting objects that encapsulate both data and behavior, leading to more modular, reusable, and adaptable systems.

# SOLID Principles
## Definition

SOLID is an acronym for five core principles of object-oriented programming: Single Responsibility Principle, Open/Closed Principle, Liskov Substitution Principle, Interface Segregation Principle, and Dependency Inversion Principle. These principles help developers create code that is more maintainable, flexible, and scalable.

# Single Responsibility Principle
## Definition

The Single Responsibility Principle (SRP) states that a class should have only one reason to change, meaning it should have a single, well-defined purpose or responsibility. This principle, one of the SOLID principles, promotes modularity, maintainability, and testability by focusing each class on a specific task.

## Examples

```
#include <iostream>
#include <string>

// Class for baking bread
class BreadBaker {
public:
    void bakeBread() {
        std::cout << "Baking high-quality bread..." << std::endl;
    }
};

// Class for managing inventory
class InventoryManager {
public:
    void manageInventory() {
        std::cout << "Managing inventory..." << std::endl;
    }
};

// Class for ordering supplies
class SupplyOrder {
public:
    void orderSupplies() {
        std::cout << "Ordering supplies..." << std::endl;
    }
};

// Class for serving customers
class CustomerService {
public:
    void serveCustomer() {
        std::cout << "Serving customers..." << std::endl;
    }
};

// Class for cleaning the bakery
class BakeryCleaner {
public:
    void cleanBakery() {
        std::cout << "Cleaning the bakery..." << std::endl;
    }
};

int main() {
    BreadBaker baker;
    InventoryManager inventoryManager;
    SupplyOrder supplyOrder;
    CustomerService customerService;
    BakeryCleaner cleaner;

    // Each class focuses on its specific responsibility
    baker.bakeBread();
    inventoryManager.manageInventory();
    supplyOrder.orderSupplies();
    customerService.serveCustomer();
    cleaner.cleanBakery();

    return 0;
}
```

# Open-Closed Principle
## Definition

The Open/Closed Principle (OCP) states that software entities (like classes, modules, or functions) should be open for extension but closed for modification. This means you should be able to add new features or behaviors to your code without having to modify the existing code. In essence, the goal is to make your code easily adaptable to new situations without introducing potential bugs or breaking existing functionality.

## Examples

```
#include <iostream>
#include <string>

// Base class for payment processing
class PaymentProcessor {
public:
    virtual void processPayment(double amount) = 0; // Pure virtual function
};

// Credit card payment processor
class CreditCardPaymentProcessor : public PaymentProcessor {
public:
    void processPayment(double amount) override {
        std::cout << "Processing credit card payment of $" << amount << std::endl;
    }
};

// PayPal payment processor
class PayPalPaymentProcessor : public PaymentProcessor {
public:
    void processPayment(double amount) override {
        std::cout << "Processing PayPal payment of $" << amount << std::endl;
    }
};

void processPayment(PaymentProcessor* processor, double amount) {
    processor->processPayment(amount);
}

int main() {
    CreditCardPaymentProcessor creditCardProcessor;
    PayPalPaymentProcessor payPalProcessor;

    processPayment(&creditCardProcessor, 100.00); // Processing credit card payment
    processPayment(&payPalProcessor, 150.00);     // Processing PayPal payment

    return 0;
}
```

# Liskov Substitution Principle
## Definition

The Liskov Substitution Principle (LSP) dictates that subclasses should be substitutable for their parent classes without altering the correctness of the program. This means that wherever a parent class object is expected, a subclass object can be used without causing unexpected behavior or errors. In essence, a subclass should behave in a way that is consistent with the behavior of its parent class. 

## Examples

```
#include <iostream>

// Base class for shapes
class Rectangle {
protected:
    double width;
    double height;

public:
    Rectangle(double w, double h) : width(w), height(h) {}

    virtual double area() const {
        return width * height;
    }

    double getWidth() const {
        return width;
    }

    double getHeight() const {
        return height;
    }

    void setWidth(double w) {
        width = w;
    }

    void setHeight(double h) {
        height = h;
    }
};

// Derived class for squares
class Square : public Rectangle {
public:
    Square(double size) : Rectangle(size, size) {}

    void setWidth(double w) override {
        width = height = w; // Ensure both width and height remain the same
    }
```

# Interface Segregation Principle
## Definition

The Interface Segregation Principle (ISP) is a guideline that encourages the creation of multiple, specific interfaces instead of one large, general interface. This principle, part of the SOLID design principles, promotes flexibility and maintainability by ensuring that clients (classes or modules) only depend on methods they actually need. By breaking down large interfaces, developers can create more focused and manageable code, reducing coupling and making it easier to extend or modify the system.

## Examples

```
#include <iostream>
#include <vector>
#include <string>

// Interface for vegetarian menu
class IVegetarianMenu {
public:
    virtual std::vector<std::string> getVegetarianItems() = 0;
};

// Interface for non-vegetarian menu
class INonVegetarianMenu {
public:
    virtual std::vector<std::string> getNonVegetarianItems() = 0;
};

// Interface for drinks menu
class IDrinkMenu {
public:
    virtual std::vector<std::string> getDrinkItems() = 0;
};

// Class for vegetarian menu
class VegetarianMenu : public IVegetarianMenu {
public:
    std::vector<std::string> getVegetarianItems() override {
        return {"Vegetable Curry", "Paneer Tikka", "Salad"};
    }
};

// Class for non-vegetarian menu
class NonVegetarianMenu : public INonVegetarianMenu {
public:
    std::vector<std::string> getNonVegetarianItems() override {
        return {"Chicken Curry", "Fish Fry", "Mutton Biryani"};
    }
};

// Class for drinks menu
class DrinkMenu : public IDrinkMenu {
public:
    std::vector<std::string> getDrinkItems() override {
        return {"Water", "Soda", "Juice"};
    }
};

// Function to display menu items for a vegetarian customer
void displayVegetarianMenu(IVegetarianMenu* menu) {
    std::cout << "Vegetarian Menu:\n";
    for (const auto& item : menu->getVegetarianItems()) {
        std::cout << "- " << item << std::endl;
    }
}

// Function to display menu items for a non-vegetarian customer
void displayNonVegetarianMenu(INonVegetarianMenu* menu) {
    std::cout << "Non-Vegetarian Menu:\n";
    for (const auto& item : menu->getNonVegetarianItems()) {
        std::cout << "- " << item << std::endl;
    }
}

int main() {
    VegetarianMenu vegMenu;
    NonVegetarianMenu nonVegMenu;
    DrinkMenu drinkMenu;

    displayVegetarianMenu(&vegMenu);
    displayNonVegetarianMenu(&nonVegMenu);

    return 0;
}
```

# Dependency Inversion Principle
## Definition

The Dependency Inversion Principle (DIP), part of the SOLID principles, states that high-level modules should not depend on low-level modules; both should depend on abstractions. In simpler terms, it advocates for programming to interfaces rather than concrete implementations.

## Examples

```
#include <iostream>
#include <string>

// Interface for version control system
class IVersionControl {
public:
    virtual void commit(const std::string& message) = 0;
    virtual void push() = 0;
    virtual void pull() = 0;
};

// Git version control implementation
class GitVersionControl : public IVersionControl {
public:
    void commit(const std::string& message) override {
        std::cout << "Committing changes to Git with message: " << message << std::endl;
    }

    void push() override {
        std::cout << "Pushing changes to remote Git repository." << std::endl;
    }

    void pull() override {
        std::cout << "Pulling changes from remote Git repository." << std::endl;
    }
};

// Team class that relies on version control
class DevelopmentTeam {
private:
    IVersionControl* versionControl;

public:
    DevelopmentTeam(IVersionControl* vc) : versionControl(vc) {}

    void makeCommit(const std::string& message) {
        versionControl->commit(message);
    }

    void performPush() {
        versionControl->push();
    }

    void performPull() {
        versionControl->pull();
    }
};

int main() {
    GitVersionControl git;
    DevelopmentTeam team(&git);

    team.makeCommit("Initial commit");
    team.performPush();
    team.performPull();

    return 0;
}
```

# Design Patterns (Creational, Structural, Behavioral)
## Definition

Design patterns are categorized into three main types: Creational, Structural, and Behavioral. Creational patterns focus on object creation, Structural patterns deal with how classes and objects are composed, and Behavioral patterns define how objects interact and communicate.

# Creational Patterns (e.g., Singleton, Factory Method, Prototype)
## Definition

Creational design patterns abstract the instantiation process. They help make a system independent of how its objects are created, composed, and represented. A class creational pattern uses inheritance to vary the class that’s instantiated, whereas an object creational pattern will delegate instantiation to another object. Creational patterns give a lot of flexibility in what gets created, who creates it, how it gets created, and, when.

# Structural Patterns (e.g., Adapter, Composite)
## Definition

Structural Design Patterns are concerned with how classes and objects are composed to form larger structures. Structural class patterns use inheritance to compose interfaces or implementations. Consider how multiple inheritances mix two or more classes into one. The result is a class that combines the properties of its parent classes.

# Behavioral Patterns (e.g., Strategy, State, Observer, Command, Chain of Responsibility)
## Definition

Behavioral Patterns are concerned with algorithms and the assignment of responsibilities between objects. Behavioral patterns describe not just patterns of objects or classes but also the patterns of communication between them. These patterns characterize complex control flow that’s difficult to follow at run-time.

# Service-Oriented Architecture (SOA)
## Definition

Service-Oriented Architecture (SOA) is a software design approach where applications are built by combining reusable, self-contained services. These services communicate with each other, often over a network, to perform business tasks. SOA emphasizes loose coupling, allowing services to be developed and deployed independently, promoting reusability and ease of maintenance.

# Metaprogramming and Reflection
## Definition

Metaprogramming involves writing programs that manipulate other programs, while reflection allows programs to examine and modify their own structure and behavior at runtime. Reflection allows a program to inspect its own internal structure, such as its classes, methods, and properties, during runtime. Reflection provides a way for programs to understand and interact with their own state. Metaprogramming can be achieved through reflection, enabling dynamic code generation, runtime modification, and self-inspection.

#  Aspect-Oriented Programming (AOP)
## Definition

Aspect-Oriented Programming (AOP) is a programming paradigm that separates cross-cutting concerns from the core business logic of an application, allowing for more modular and maintainable code. In essence, AOP modularizes concerns like logging, security, or transaction management, which often appear in multiple parts of a program, into separate units called aspects. These aspects can be then applied to various parts of the code where these concerns are relevant, without altering the original code.

# Resources & References
[GeeksforGeeks: Object-Oriented Design](https://www.geeksforgeeks.org/oops-object-oriented-design/)

[GeeksforGeeks: SOLID Principles](https://www.geeksforgeeks.org/solid-principle-in-programming-understand-with-real-life-examples/)

[GeeksforGeeks: Single Responsibility Principle](https://www.geeksforgeeks.org/single-responsibility-in-solid-design-principle/)

[GeeksforGeeks: Open-Closed Principle](https://www.geeksforgeeks.org/open-closed-principle-in-java-with-examples/)

[Stackify: Liskov Substitution Principle](https://stackify.com/solid-design-liskov-substitution-principle/)

[Stackify: Interface Segregation Principle](https://stackify.com/interface-segregation-principle/)

[GeeksforGeeks: Dependency Inversion Principle](https://www.geeksforgeeks.org/dependecy-inversion-principle-solid/)

[GeeksforGeeks: Design Patterns (Creational, Structural, Behavioral)](https://www.geeksforgeeks.org/introduction-to-pattern-designing/)

[GeeksforGeeks: Service-Oriented Architecture (SOA)](https://www.geeksforgeeks.org/service-oriented-architecture/)

[DEV Community: Metaprogramming and Reflection](https://dev.to/bshadmehr/reflecting-on-pythons-reflection-a-guide-to-metaprogramming-basics-1bhk)

[GeeksforGeeks: Aspect-Oriented Programming (AOP)](https://www.geeksforgeeks.org/aspect-oriented-programming-aop-in-spring-framework/)