Cyan is technically a _transpiled_ language, as it translates Cyan source directly into C++ source before finally compiling to machine code. Cyan is dynamically typed, and behind the scenes, everything is an object (as in there are no true primitives). There is a reduced notion of type; properties and methods can be added to any variable at runtime, with no effect on the other variables of the same "type" with which they were initialized. Methods are, strictly speaking, static functions attached to objects the same way any other variable would. 

# Cyan Automatic Memory Management

## The Stack
Cyan tries to use stack memory whenever possible. If an object is too large, it is allocated to the heap. Whenever an object is referenced by another *reference-type* object in a higher (more global) scope, it keeps track of that reference. At the end of the object's supposed lifetime, it goes through its referencers and picks the one in the highest scope. That object is then recursively copied into said higher scope and the original copy is deleted. If there are no other objects that reference it, it is deleted without being copied. If the object itself is a value-type, the instant it becomes referenced by another object, it is immediately copied.

## The Heap
Coming soon, I still have to think up some way in which this can work.