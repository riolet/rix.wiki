#Pre 1.0
There are many tasks remaining for the Ritchie language before it reaches 1.0 status.
###Critical tasks still to do:
####Codeblocks
Code blocks are meant to be chunks of code that can be called on an moved around as needed.  They should be able to access the variables local to their definition when invoked, but the exact rules surrounding that have not yet been clearly defined.  

Motivation is to fulfill the Subject-Verb-Object paradigm in the case of if-elif-else statements, loops, and other constructs. 

Additional use cases would be as anonymous functions.  For example the codeblock could be a parameter for a sort function.

The main current idea around implementation in C is to implement code blocks as functions that take (as parameters) pointers to all the variables they access inside. This approach is complex because the function that takes a CodeBlock as a parameter would need to be overloaded (duplicated) with all CodeBlock input signatures known.
i.e. 
```
n = 1
m = 1
n>m if
  n++
n<m if
  m++
n==m if
  n--
  m--
```
would produce:
```
Boolean Boolean_if_CodeBlock1(Boolean b, void (*)(Integer* n)) { ... }
void _CodeBlock1(Integer* n) { (*n)++; }
Boolean Boolean_if_CodeBlock2(Boolean b, void (*)(Integer* m)) { ... }
void _CodeBlock2(Integer* m) { (*m)++; }
Boolean Boolean_if_CodeBlock3(Boolean b, void (*)(Integer* n, Integer* m)) { ... }
void _CodeBlock3(Integer* n, Integer* m) { (*n)--; (*m)--; }
```
This is not ideal.

####Conditionals
Conditional statements have been started and will work in simple primitive situations.  The intended implementation is Subject-Verb-Object as "\<Boolean\> if \<CodeBlock\>". The [full intended outcome](https://github.com/riolet/ritchie/wiki/Conditionals).

The issue right now is that when `elif` and `else` are used in conjunction with an `if`, they do not actually chain together nor guarantee a single block would run.  The current implementation will independently evaluate every conditional, which can easily produce incorrect results.

####Collections and Generics
Ritchie's standard dialect needs collections in order to be useful, and the way to do collections properly requires generics.  There is currently no direction on the implementation of generics nor any example code that would work when generics are implemented. 

####Super/Base/Parent
When invoking the constructor of a child class, one commonly invokes the constructor of it's parent class. Sometimes it's useful when overriding a function to call the base implementation and run your code after it.  Currently there is no way to call parent class functions in Ritchie.

####Polymorphism
Given a `Rectangle` class and a child class `Square`, a function that takes a `Rectangle` as an argument should be invocable with a `Square` as an argument.  This does not work right now in Ritchie.

####Memory Allocation
The Ritchie compiler allocates a lot of memory over the course of compiling a rit file. Every Object* used in the parser is dynamically allocated and never freed. There is a cleanup function for properly freeing an Object* in ObjectTree.c, however it was not tested or used.

It is recognized that this is a problem, however it was decided to focus on functionality over efficiency in our initial implementation of the compiler.

###Supplementary tasks still to do:
* null operator (~)  as in myObject = ~. (myObject == 0 works, myObject = 0 doesn't work)
* Assignment function definition (:=) will allow the subject of the function have it's type inferred.
* Unary negative operator (-)
* Boolean negation operator (!)
* Bitwise operators (^ & | << >>)
* Math operator precedence
* Implement abstract functions (ha!)
* allow importing C header files (and allow declaring external variables in Ritchie)
* implement the Ritchie Standard Library in Ritchie itself


###Wishlist tasks to complete
* Functions usable as invocable variables in Ritchie
* CodeBlock usable as invocable variables in Ritchie

##Fully working features
* Integers
* Floats
* Type inference
* functions (none, one, two+ parameters) `:`
* return statements `->`
* functions (void return)
* function invocation
* RSL functions print and echo
* Int/Float assignment/declaration
* math expressions (without precedence) `+`, `-`, `*`, `/`, `%`
* chain assignment (with new variables) `(a = (b = 4))`
* //single line comments
* exponent operator `^^`
* RSL function exponent
* augmented assignment operators (`+=`, `-=`, `*=`, `/=`)
* for loops
* while loops
* Strings, String concatenation functions
* if statements
* elif statements
* else statements
* comparators `<`, `>`, `<=`, `>=`, `==`, `<>`, `!=`
* boolean logic operators `&&`, `||`
* Approximate line numbers on errors (other than segmentation faults)
* Class definition, members and methods
* Class constructors, class method invocation
* Class inheritance
* ? operator (to reference previous statement result)
* Ritchie imports statements to include other files
* # C code insertion #