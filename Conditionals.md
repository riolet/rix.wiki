If statements are subject-verb-object statements.
The subject is the condition, the verb is `if` and the object is a code block.
```
(n > 10) if
    print "greater than 10!"
```

The else block is also subject-verb-object, and as such can be used independently.
```
(n > 10) else
    print "not greater than 10!"
```

You can ask an else to use the result of the previous condition with a `?` token. The ? represents the result of the previous statement in the current statement.
```
(n > 10) if
    print "greater than 10!"
? else
    print "not greater than 10!"
```

or if you wish to test multiple conditions, elif is your verb.
```
(n > 10) if
    print "greater than 10!"
? elif (n < 10)
    print "less than 10!"
? else
    print "equal to 10!"
```

Once again, the elif can be used by itself, although it's less intuitive in isolation:
```
(n < 10) elif (n != 12)
    print "n is greater than or equal to 10, but isn't 12."
```