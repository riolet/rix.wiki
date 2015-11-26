#Declarations
Types are inferred automatically
```
myInt = 4
myFloat = 2.6
myString = 3 + "hello"
myBoolean = 4 < 10
myTernary = myInt <> 16
```

#Conditionals
Indentation identifies the code blocks
```
n > 5 && n < 10 if
  doStuff
  doOtherStuff
? elif n == 10
  doStuff
? else
  doBackupStuff
```

#Functions
The `:` token means regular function.
The `:=` token means assignment function (for use in declaring variables)

Template:
```
<return type> : <name> [paramType1 paramName1, ...]
  <statements>
  -> <return value>
```
Indentation identifies the code blocks.
Actual code:
```
Integer : sum Integer n1, Integer n2
  sum = n1 + n2
  -> sum

: voidReturn String msg
  print msg

Integer: One
  -> 1
```

#Loops
```
n for 1, 4
  print n

n > 5 while
  print n
  n = n - 1
```
#Classes
Template:
```
<classname> :: <parentname>
  <member> = <memberType>

  ::: <parameters>  //constructor

  <type> : <name> <parameters> //method (identical for static method)
```
for example:
```
Rectangle :: BaseType
    width = Integer
    height = Integer

    ::: Integer width, Integer height
        $.width = width
        $.height = height

    Integer : perimeter
        -> 2 * (width + height)
    Integer : area Integer w, Integer h
        -> w*h

myRect = Rectangle 3, 5
print "myRect perimeter is " + myRect.perimeter
print "a 3x9 rect has area " + Rectangle.area 3, 9
```

#File Imports
```
import "file.rit"
```
Appends data from "file.rit" to the top of the importing file. 
Will recursively add all of the imports inside the imported file as well.

#Adding C code
```
Integer : add Integer first, Integer second
    -> first + second

i = 5                 //Integer i
k = 2                 //Integer k
```
Now we will mess with the variables behind the scenes
and call the function from C.

Character '#' allows you to import C code. The import is terminated by the same character.
```
print add i , k         //prints 7

#                   
i = 6;
printf("%d \n", add_$_Integer_$_Integer( i , k ) );  //prints 8
#                   

print add i , k     //prints 8 as well since 'i' was changed at the source
```
For more info on how functions can be accessed using inserted C code check out
[Compiled Ritchie Naming](https://github.com/riolet/ritchie/wiki/Compiled-Ritchie-Names).

Also remember that if you want to insert the C code into a function or a class (which is dangerous)
make sure to put the '#' characters to the same indentation level as where the code should be placed.