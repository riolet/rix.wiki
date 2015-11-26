The `?` operator is a special symbol in Ritchie that refers to the previously calculated result. 
The original intent was for use in conditional statements, but it is also available as a general tool.
The following is valid Ritchie syntax;
```
a = 5
print ?
b = a * 10
print ?
1 + 1
print ?
a > b
? if
  print "greater"
? else
  print "lesser"
```
And the output is as follows:
```
5
50
2
lesser
```
