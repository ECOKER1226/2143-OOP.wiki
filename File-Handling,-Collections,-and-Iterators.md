# File I/O in OOP
## Definition

File I/O (Input/Output) refers to the process of reading data from or writing data to a file on a computer's storage system, often achieved through dedicated object classes that encapsulate file operations like opening, reading, writing, and closing, allowing for a structured and manageable way to interact with persistent data on disk, treating files as objects with methods to access and manipulate their content.

# Collections and Iterators

## Definition

A collection is a data structure that holds a group of objects together, allowing you to manage them as a single unit, while an iterator is an object that provides a way to access and traverse through the elements of a collection one by one, without exposing the underlying data structure of the collection itself; essentially, an iterator acts like a pointer that moves through the collection's elements sequentially.

## Examples

```
// C++ program to show how to use iterator to
// traverse vector container
#include <bits/stdc++.h>
using namespace std;
int main() {
    vector<int> arr = {1, 2, 3, 4, 5};

    // Defining an iterator pointing to
    // the beginning of the vector
    vector<int>::iterator first =
      arr.begin();

    // Defining an iterator pointing to the
  	// end of the vector
    vector<int>::iterator last =
      arr.end();
  
  	// Iterating the whole vector
  	while(first != last) {
      cout << *first << " ";
      first++;
    }

    return 0;
}
```

# Generics and Templates

## Definition

Generics and templates both refer to a programming technique that allows you to write code that can operate on different data types by using placeholder type parameters, which are then replaced with concrete types at compile time, enabling code reuse and type safety across various data types; in most languages, generics is the more commonly used term, while templates is often specifically associated with C++ implementation of this feature. 

# Resources & References
[Learn Microsoft: File I/O](https://learn.microsoft.com/en-us/dotnet/standard/io/)

[GeeksforGeeks: Iterators](https://www.geeksforgeeks.org/iterators-c-stl/)

[Learn Microsoft: Generics and Templates](https://learn.microsoft.com/en-us/cpp/extensions/generics-and-templates-visual-cpp?view=msvc-170)