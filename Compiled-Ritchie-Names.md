When Ritchie gets compiled to C code, the names of functions are altered to reduce the likelihood of name collisions. 

Given the following Ritchie code:
```
myInt = 4
myString = "hello"
Integer : myFunc
  -> 0
MyClassA :: BaseType
  Integer : myFunc
    -> 1
MyClassB :: MyClassA
  Integer : myFunc
    -> 2
Float : myFuncWithParams Float f, String s, Boolean b
  -> 1.5
Float : myFuncWithParams Integer n
  -> 1.5
1 > 2 if
  print "1 is greater"
? else
  print "2 is greater"
```
The following symbols are created in C:
```
Integer myInt;
String myString;
struct BaseType_$_MyClassA;
struct MyClassA_$_MyClassB;
Integer MyClassA_$_myFunc();
Integer MyClassB_$_myFunc();
Integer Undefined_$_myFunc();
Float myFuncWithParams_$_Float_$_String_$_Boolean(Float f, String s, Boolean b);
Float myFuncWithParams_$_Integer(Integer n);
_$_Last _$_prev; //union for the ? of the else statement
```
