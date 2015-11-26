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
The following symbols are created in the resultant header file:
```
in the header file:

union _$_Last
Integer myFunc() 
struct _$_MyClassA
Integer MyClassA_$_myFunc(MyClassA * self)
MyClassA * MyClassA_$_MyClassA()
struct _$_MyClassB
Integer MyClassB_$_myFunc(MyClassB * self)
MyClassB * MyClassB_$_MyClassB()
Float myFuncWithParams_$_Float_$_String_$_Boolean(Float f, String s, Boolean b)
Float myFuncWithParams_$_Integer(Integer n)
```
and in the main() source file:
```
Integer myInt;
String myString;
_$_Last _$_prev;
```
