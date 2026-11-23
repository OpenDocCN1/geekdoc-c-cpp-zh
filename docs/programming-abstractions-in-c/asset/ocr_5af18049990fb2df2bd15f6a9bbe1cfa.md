![](bbox=[0.51, 0.12, 0.63, 0.16])

Once you have the map, you can use put to establish new associations. For example, if you call

```
symbolTable.put("pi", 3.14159);
```

the conceptual effect is to add an association between the key "pi" and the value 3.14159, as follows:

![](bbox=[0.51, 0.29, 0.65, 0.33])

Calling

```
symbolTable.put("e", 2.71828);
```

would add a new association between the key "e" and the value 2.71828, like this:

![](bbox=[0.51, 0.43, 0.65, 0.46])

You can then use get to retrieve these values. Calling symbolTable.get("pi") would return the value 3.14159, and calling symbolTable.get("e") would return 2.71828.

Although it hardly makes sense in the case of mathematical constants, you could change the values in the map by making additional calls to put. You could, for example, reset the value associated with "pi" (as an 1897 bill before the Indiana State General Assembly sought to do) by calling

```
symbolTable.put("pi", 3.0);
```

which would leave the map in the following state:

![](bbox=[0.51, 0.67, 0.65, 0.7])

At this point, calling symbolTable.containsKey("pi") would return true; by contrast, calling symbolTable.containsKey("x") would return false.