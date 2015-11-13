Ritchie has a small collection of predefined types
```
BaseType //Base type for all types. Has no members.
Number :: BaseType  // parent for numeric types. Has no members.
Integer :: Number // Integer numbers
Float :: Number // Floating point numbers
String :: BaseType // Strings (with length as a member)
Boolean :: BaseType // One of true or false
Ternary :: BaseType // One of lt, eq, gt.  (Less than, Equal, Greater than)
Stream :: BaseType // Equivalent to FILE* in C
```