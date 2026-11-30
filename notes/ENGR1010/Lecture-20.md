---
layout: default
title: "ENGR1010: Lecture 20 - C++ Basics aren't basic at all!"
---

# ENGR1010: Lecture 20 - C++ Basics aren't basic at all!

## Key takeaways:
Constructor and Destructor;
new and delete;
const in C++;
Pointers and References;
Read and Write Text Files
Operator Overloading.

## Constructor
So as I understand it, constructors are basically a simple way for us to initialize a user-defined class, and can actually be replaced by using explicitly 
defined **public** functions that have access to the **private** variables. However, **constructors** are automatically called every time we declare a new 
variable of the specific class, so we must make sure enough arguments are passed to the declaration statement, or else the creation of the new variable 
might fail.

## Destructor
We add a **~** in front of the constructor name to create the destructor, which destroy the object once it is no longer needed. However, we must note that 
a destructor, unlike constructors, have no input parameters.

## Constant Pointers v.s. Pointer Constants
|`const int * p`|`int const * p`|`int * const p`|
|-------------------|----------------|----------------|
|pointer to constant|pointer to constant|constant pointer|
|can change pointer|can change pointer|can NOT change pointer|
|can NOT changer value|can NOT change value|can NOT change value|

## Reference
For a local function to modify a global value, we can either **pass by address**:

int* f (int * x){
  ...
  return x;
}

Or we can **return a reference**:

int& g(int& x){
  ...
  return x;
}

Here, the reference before **g** means we're returning a reference type, eg. __int& b = g(a)__ means b refers to the same value as a, and we no longer need
to create a separate storage space to store a copy of a.

Therefore, the passing of references avoids creating many copies of the same variable, thus reduce to need of memory storage.

## ifstream and ofstring
After including <fstream>, we can use **ifstream** and **ofstream** to open files and input/ output to them.

In **ifstream fin("data.txt");**, **fin** is the name of the storage space used to store all the input from **data.txt**, sort of like a file pointer.
Therefore, we can change it to any other name, as long as the two are the same later in **fin >> int a**.

## Where does CLion read the files?
Well, after experiment, I found out that CLion only read from the **cmake-build-debug** folder local to the current project, and GPT told me that we can 
change the working directory manually, or use

ifstream fin("input.txt");	Working directory
ifstream fin("../input.txt");	Parent directory
ifstream fin("/Users/.../input.txt");	Absolute path

to refer to the files in other directories.

Therefore, when the program seems to compile normally but doesn't give any correct output, better check the working directory to see whether there is the 
right file stored there. It is very important to check if the file open function is successful.

[← Back to home](/)
