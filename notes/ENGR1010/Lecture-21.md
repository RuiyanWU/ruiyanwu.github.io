---
layout: default
title: "ENGR1010: Lecture 21 - C++? Very Advanced!"
---

# ENGL1010: Lecture 21 - C++? Very Advanced!

## Key takeaways
1 Copy Constructor;
2 const Member Function;
3 friend;
4 Templates and Generic Programming;
5 <vector> and <algorithm>;
6 <map>.

## Too Shallow!
I've learned about shallow copies, which are basically just member-wise copy from an object to another, so there pointers in the new object will be 
pointing to the same address as the old, and no separate storage space will be allocated.

Therefore, to avoid modifying the original object, we can write a "deep copy" ourselves. Just manually overload the operator **=** using 
**operator=()** to allocate adequate memory using **new**, and use a for loop to copy the values in the original address I=to the new one.

Remember to return a reference, not a temporary value! By returning a variable with its own memory address, we can do strings operation.

## Initialization
When we initialize a certain variable, we can use the copy constructor, which takes an existing object of a the same class as the operand, and 
creates another object identical to it.

Moreover, we can use both: **int x = 5;** and **int x(5);** to initialize a variable.

## Const Member Function
When you have a constant input argument, the function shouldn't and can't modify the input, so any local function that uses the argument should be
labeled as a constant function in the prototype like this:

__ReturnType FunctionName () **const**__

## Friends <3
Well to have access to private variables, we can declare certain functions or class as a **friend** of the object.
However, just like irl, the declaration of friendship must be done by the owner of the variable, isn't two sided, and doesn't contaminate (eg.
附庸的附庸不是我的附庸)

## Iterators
So for vector iterators, we can always use incrementation **++** and **<**s to compare the iterator position, as they are random-access iterators.
However, for list iterators, the position might be stored and determined differently, so we cannot simple increment or compare the size of two 
list iterators. Therefore, it's best to use **it1 != it2** instead of **it1 < it2** when setting stop conditions.

## vector reallocation
When a vector is full, the program automatically reallocates memory to store the new element. However, it is worth mentioning that the reallocated 
memory isn't directly after the original vector, meaning we don't simply add more space behind. Instead, we store the content to a newly allocated 
memory space and **delete** the old. Therefore, all former iterators and pointers pointing to the old vector will be useless after reallocation.
As for insertion, only the elements after the inserting point will be affected. (if the original vector isn't full, that is.)

## Erase
**erase(first, last)** erases the elements in [first, last). If first and last are the same position, we simply erase nothing!

## Map
As all the elements in **map**s are ordered automatically, we can actually have access to the nth element in a map by using **map.at(n)**.

[← Back to home](/)
