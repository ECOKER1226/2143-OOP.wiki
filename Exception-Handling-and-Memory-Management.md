# Exception Handling
## Definition

Exception handling allows you to gracefully manage errors and unexpected situations during program execution, improving code robustness and readability by separating error handling logic from the main program flow. 

## Examples

<img src="https://media.geeksforgeeks.org/wp-content/uploads/20250411180615892273/cpp-exception-hierarchy.png" width="480">

<img src="https://media.geeksforgeeks.org/wp-content/uploads/20250403101542612150/try_and_catch.webp" width="480">


# Memory Management (Garbage Collection, Pointers)
## Definition

Memory management involves allocating and deallocating memory for objects, which can be done manually using pointers or automatically through garbage collection. Garbage collection automatically reclaims unused memory, reducing errors like memory leaks and dangling pointers, while manual memory management offers more control but increases the risk of errors.

# Automatic and Manual Memory Allocation
## Definition

Memory allocation can be either automatic (managed by the language runtime) or manual (managed by the programmer). Automatic memory management, like garbage collection, simplifies development but can introduce performance overhead, while manual management offers more control but risks memory leaks and dangling pointers.

# Smart Pointers (C++ Specific)
## Definition

A smart pointer is a class that wraps a raw pointer, automatically managing the memory of the object it points to, ensuring that the object is properly deleted when it goes out of scope, effectively preventing memory leaks and simplifying memory management by utilizing the "Resource Acquisition Is Initialization (RAII)" principle; essentially acting as a proxy for a raw pointer with built-in memory cleanup capabilities.

# Resources & References

[GeeksforGeeks: Exception Handling](https://www.geeksforgeeks.org/exception-handling-c/)

[Simplilearn: Memory Management](https://www.simplilearn.com/tutorials/cpp-tutorial/cpp-memory-management#:~:text=In%20C%20language%2C%20we%20use,and%20deallocation%20are%20done%20manually.)

[Learn Microsoft: Smart Pointers](https://learn.microsoft.com/en-us/cpp/cpp/smart-pointers-modern-cpp?view=msvc-170)