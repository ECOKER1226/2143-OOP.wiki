# Smart Pointers (C++ Specific)
## Definition

A smart pointer is a class that wraps a raw pointer, automatically managing the memory of the object it points to, ensuring that the object is properly deleted when it goes out of scope, effectively preventing memory leaks and simplifying memory management by utilizing the "Resource Acquisition Is Initialization (RAII)" principle; essentially acting as a proxy for a raw pointer with built-in memory cleanup capabilities.

## Examples

# Resources & References

[Learn Microsoft: Smart Pointers](https://learn.microsoft.com/en-us/cpp/cpp/smart-pointers-modern-cpp?view=msvc-170)