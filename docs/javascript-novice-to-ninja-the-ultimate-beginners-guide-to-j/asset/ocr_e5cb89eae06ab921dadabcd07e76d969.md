```
<< 5
```

A method is an action that a primitive data type or object can perform. To call a method, we use the dot operator (.) followed by the name of the method, followed by parentheses (this is a useful way to distinguish between a property and a method — methods end with parentheses). For example, we can write a string in all capital letters using the `toUpperCase()` method:

```
name.toUpperCase();
<< 'ALEXA'
```

Or the `toLowerCase()` method, which will write my name in all lower-case letters:

```
name.toLowerCase();
<< 'alexa'
```

If you want to know which character is at a certain position, you can use the `charAt()` method:

```
name.charAt(1);
<< 'l'
```

This tells us that the character1 is at position 1. If you were thinking that it should be A, this is because the first letter is classed as being at position 0 (you'll find that counting usually starts at zero in programming!).

If you want to find where a certain character or substring appears in a string, we can use the `indexOf()` method: