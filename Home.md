
# This page will be a dump of all incomplete or incoherent concepts I've came across.

Date: 09/20/2026
Type: Log

(1) what are `lvalue`
```
Each dereference removes one level:

int ***r
    |
   *r      -> int **
  **r      -> int *
 ***r      -> int

And address-of adds one level:

x          -> int
&x         -> int *
&&x        -> NOT valid ordinary C syntax

Why can't we normally write &&x?

Because &x produces an address value, not an lvalue object whose address can simply be taken in that manner.
```
We cannot do `&&x` because it is not lvalue object thus, _**"We'll revisit lvalues later."**_


(2)
I don't know where `constant pointer to integer` will be used.

(3)
I don't understand void pointer or `void *`

(4)
I don't understand the malloc aspect, `This will become very important when we learn heap abstraction` I don't know if we are going to cover the dynamic allocation in our first attempt at program analysis. I also don't fully understand dynamic allocation either.

(5)
What exactly are function pointers and what are they used for; how does function pointer get allocated space in the memory for compilation. How does any object get memory allocation in the memory.



This branch will be to practice writing your own LLVM simple pass and progress towards writing a program analysis.

does `void *` as a generic object address can assume whatever the type of the object it is going to point, if so how does it knows, does it knows at compile time whether it's going be a struct or class or int or double or string etc.

    going down a rabit hole of pointers and understanding it's syntax
        how does dynamic allocation work
            now understanding pointers-to-functions
