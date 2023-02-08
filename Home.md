## Introduction

[[Basic Usage]]

[[Create a library for use in Pure]]

### Who should use Pure

* Programming Beginner
* C# Veterans
* Those looking for alternative to Python for automation.

# Pure - The Scripting Language

## Declare Variables

You can declare variables using keyworf `var`. Variables must be declared and initialized before it can be used. There is no need for semicolons when declare variables.

```C#
var a = 5 // Good
b = 7 // Bad: b is not defined
```

## Import Libraries

Use `Import(<Library Name>)` to import libraries. Libraries should be available under PATH as .Net 7 (or .Net Standard) DLL files.

A library is a collection of C# functionalities. It can optionally expose a static Main class, the methods of which will become available at global scope upon import.

## 1D Vectot Numerics

Pure supports simple MATLAB like vector numerics.

You can define a vector this way: `var a = [1, 2, 3, 4, 5]`. That is, use square brackets of numerical values to assign to a variable.

Vectors support arithmetics: 

```c#
var a = [1, 2, 3]
var b = 5
a + b
```