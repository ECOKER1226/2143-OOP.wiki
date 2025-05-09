# Object Relationships (Association, Aggregation, Composition)
## Definition

Object relationships define how classes and objects interact and depend on each other. These relationships are essential for building robust, maintainable, and scalable software. Association is the broadest type of relationship, indicating a connection or link between objects. It implies that objects can exist independently and interact without one owning or controlling the other. Aggregation is a specific form of association where one object (the whole) contains (has-a) collection of other objects (the parts). Importantly, the parts can still exist independently of the whole. Composition is a strong form of aggregation, where the whole owns the parts, and the parts cannot exist without the whole. The parts are entirely dependent on the whole for their existence.

## Examples

<img src="https://media.geeksforgeeks.org/wp-content/uploads/Associatn.png" width="480">

### Association Example

```
// Java Program to illustrate the
// Concept of Association

// Importing required classes
import java.io.*;
import java.util.*;

// Class 1
// Bank class
class Bank {

    // Attributes of bank
    private String bankName;
    private Set<Employee> employees;
  
    // Constructor of Bank class
    public Bank(String bankName)
    {
        this.bankName = bankName;
    }

    // Method of Bank class
    public String getBankName()
    {
        // Returning name of bank
        return this.bankName;
    }

    public void setEmployees(Set<Employee> employees)
    {
        this.employees = employees;
    }
  
    public Set<Employee> getEmployees()
    {
        return this.employees;
    }
}

// Class 2
// Employee class
class Employee {
  
    // Attributes of employee
    private String name;
  
    // Constructor of Employee class
    public Employee(String name)
    {
        // this keyword refers to current instance
        this.name = name;
    }

    // Method of Employee class
    public String getEmployeeName()
    {
        // returning the name of employee
        return this.name;
    }
}

// Class 3
// Association between both the
// classes in main method
class AssociationExample {

    // Main driver method
    public static void main(String[] args)
    {
        // Creating Employee objects
        Employee emp1 = new Employee("Ridhi");
          Employee emp2 = new Employee("Vijay");
        
          // adding the employees to a set
        Set<Employee> employees = new HashSet<>();
        employees.add(emp1);
          employees.add(emp2);

          // Creating a Bank object
          Bank bank = new Bank("ICICI");
      
          // setting the employees for the Bank object
        bank.setEmployees(employees);
        
          // traversing and displaying the bank employees 
          for (Employee emp : bank.getEmployees()) {
              System.out.println(emp.getEmployeeName()
                                 + " belongs to bank "
                                 + bank.getBankName());
        }
    }
}
```

### Aggregation Example

```
// Java program to illustrate
// Concept of Aggregation

// Importing required classes
import java.io.*;
import java.util.*;

// Class 1
// Student class
class Student {

    // Attributes of Student
    private String studentName;
    private int studentId;

    // Constructor of Student class
    public Student(String studentName, int studentId)
    {
        this.studentName = studentName;
        this.studentId = studentId;
    }

    public int getstudentId() { 
      return studentId; 
    }

    public String getstudentName() {
      return studentName; 
    }
}

// Class 2
// Department class 
// Department class contains list of Students
class Department {

    // Attributes of Department class
    private String deptName;
    private List<Student> students;

    // Constructor of Department class
    public Department(String deptName, List<Student> students)
    {
        this.deptName = deptName;
        this.students = students;
    }

    public List<Student> getStudents() {
      return students; 
    }

    public void addStudent(Student student)
    {
        students.add(student);
    }
}

// Class 3
// Institute class
// Institute class contains the list of Departments
class Institute {

    // Attributes of Institute
    private String instituteName;
    private List<Department> departments;

    // Constructor of Institute class
    public Institute(String instituteName,
                     List<Department> departments)
    {
        // This keyword refers to current instance itself
        this.instituteName = instituteName;
        this.departments = departments;
    }

    public void addDepartment(Department department)
    {
        departments.add(department);
    }

    // Method of Institute class
    // Counting total students in the institute
    public int getTotalStudentsInInstitute()
    {
        int noOfStudents = 0;
        List<Student> students = null;

        for (Department dept : departments) {
            students = dept.getStudents();

            for (Student s : students) {
                noOfStudents++;
            }
        }
        return noOfStudents;
    }
}

// Class 4
// main class
class AggregationExample {

    // main driver method
    public static void main(String[] args)
    {
        // Creating independent Student objects
        Student s1 = new Student("Parul", 1);
        Student s2 = new Student("Sachin", 2);
        Student s3 = new Student("Priya", 1);
        Student s4 = new Student("Rahul", 2);

        // Creating an list of CSE Students
        List<Student> cse_students = new ArrayList<Student>();
        cse_students.add(s1);
        cse_students.add(s2);

        // Creating an initial list of EE Students
        List<Student> ee_students = new ArrayList<Student>();
        ee_students.add(s3);
        ee_students.add(s4);

        // Creating Department object with a Students list
        // using Aggregation (Department "has" students)
        Department CSE = new Department("CSE", cse_students);
        Department EE = new Department("EE", ee_students);

        // Creating an initial list of Departments
        List<Department> departments = new ArrayList<Department>();
        departments.add(CSE);
        departments.add(EE);

        // Creating an Institute object with Departments list
        // using Aggregation (Institute "has" Departments)
        Institute institute = new Institute("BITS", departments);

        // Display message for better readability
        System.out.print("Total students in institute: ");

        // Calling method to get total number of students
        // in the institute and printing on console
        System.out.print(
            institute.getTotalStudentsInInstitute());
    }
}
```

### Composition Example

```
// Java program to illustrate
// Concept of Composition

// Java program to illustrate the Concept of Composition

// Importing required classes

import java.io.*;
import java.util.*;

// Room class
class Room {

    private String roomName;

    public Room(String roomName) {
        this.roomName = roomName;
    }

    public String getRoomName() {
        return roomName;
    }
}

// House class
class House {

    private String houseName;
    private List<Room> rooms;

    public House(String houseName) {
        this.houseName = houseName;
        this.rooms = new ArrayList<>();
    }

    public void addRoom(Room room) {
        rooms.add(room);
    }

    public List<Room> getRooms() {
        return new ArrayList<>(rooms);
    }

    public int getTotalRooms() {
        return rooms.size();
    }
}

// Main class
class CompositionExample {

    public static void main(String[] args) {
        House house = new House("Dream House");

        house.addRoom(new Room("Living Room"));
        house.addRoom(new Room("Bedroom"));
        house.addRoom(new Room("Kitchen"));
        house.addRoom(new Room("Bathroom"));

        int r = house.getTotalRooms();
        System.out.println("Total Rooms: " + r);

        System.out.println("Room names: ");
        for (Room room : house.getRooms()) {
            System.out.println("- " + room.getRoomName());
        }
    }
}
```

# Composition vs Aggregation
## Definition

Composition is a stronger form of aggregation, meaning that when a whole object is destroyed, its part objects are also destroyed, whereas in aggregation, the part objects can exist independently of the whole object; essentially, composition signifies a more tightly coupled part-of relationship, while aggregation represents a looser has-a relationship between objects.

# Delegation
## Definition

Delegation refers to one object (the delegator) forwarding a method call to another object (the delegate) to handle the responsibility. This allows the delegator to reuse the functionality of the delegate without having to inherit from it. Delegation is a design pattern that promotes code reuse and flexibility by enabling objects to rely on other objects to perform specific tasks.

# Cohesion and Coupling
## Definition

Cohesion refers to the degree to which elements within a module or class are related and focused on a single, well-defined purpose. Coupling, on the other hand, refers to the degree of interdependence between different modules or classes.

# Encapsulation vs Information Hiding
## Definition

Encapsulation refers to the practice of bundling data and methods together within a class, while information hiding is the concept of restricting direct access to certain data within an object, essentially hiding implementation details and only exposing necessary functionalities to the outside world, allowing for changes to internal code without affecting how the object is used by other parts of the program.

# Separation of Concerns (SoC)
## Definition

Separation of Concerns (SoC) is a design principle that emphasizes separating different functionalities or responsibilities into distinct and independent modules or components. This helps to make code more modular, maintainable, and easier to understand.

# Dependency Injection
## Definition

Dependency injection is a design pattern that promotes loose coupling by allowing classes to receive their dependencies from an external source rather than creating them internally. This improves modularity, testability, and maintainability by decoupling objects from their specific implementations.

# Message Passing
## Definition

Message passing refers to the way objects interact and communicate with each other by sending and receiving messages. These messages, often in the form of method calls, trigger specific actions or modifications within the recipient object. Essentially, it's a mechanism for objects to request services from other objects, leading to the exchange of information and the execution of actions.

# Mixin Classes
## Definition

Mixin classes are special classes that provide functionality to other classes, but are not meant to be instantiated on their own. They are typically used for code reuse and to avoid the complexities of multiple inheritance. Mixins offer a way to include methods and properties from one class into another without inheriting from it, acting as a "partial" class.

# Type Hinting and Type Safety in OOP
## Definition

Type hinting involves adding explicit annotations to your code to specify the expected data types of variables, function parameters, and return values. Type safety refers to the degree to which a programming language prevents type errors – situations where operations are performed on incompatible data types, leading to unexpected behavior.

# Resources & References
[GeeksforGeeks: Object Relationships (Association, Aggregation, Composition)](https://www.geeksforgeeks.org/association-composition-aggregation-java/)

[GeeksforGeeks: Delegation](https://www.geeksforgeeks.org/object-delegation-in-cpp/)

[GeeksforGeeks: Cohesion and Coupling](https://www.geeksforgeeks.org/software-engineering-coupling-and-cohesion/)

[Simplilearn: Encapsulation vs Information Hiding](https://www.simplilearn.com/tutorials/cpp-tutorial/data-hiding-in-cpp#:~:text=The%20main%20difference%20between%20data,hiding%20is%20considered%20data%20encapsulation.)

[GeeksforGeeks: Separation of Concerns (SoC)](https://www.geeksforgeeks.org/separation-of-concerns-soc/)

[TechTarget: Dependency Injection](https://www.techtarget.com/searchapparchitecture/definition/dependency-injection#:~:text=Dependency%20injection%20is%20a%20technique,carry%20out%20its%20intended%20function.)

[GeeksforGeeks: Message Passing](https://www.geeksforgeeks.org/message-passing-in-java/)

[Dagster: Type Hinting](https://dagster.io/blog/python-type-hinting)