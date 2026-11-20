```
parseInt('2.4', 10);
<< 2
```

Be careful not to think that this is rounding the number to the nearest integer; it simply removes the part after the decimal point, as seen in this example:

```
parseInt('2.9', 10);
<< 2
```

There is also a similar function called parseFloat() that converts strings into floating point decimal numbers:

```
parseFloat('2.9', 10);
<< 2.9
```

# ## Undefined

Undefined is the value given to variables that have not been assigned a value. We've already seen it used earlier in this chapter when variables are declared without being assigned a value. It can also occur if an object's property doesn't exist or a function has a missing parameter. It is basically JavaScript's way of saying "I can't find a value for this."

# ## Null

Null means "no value". It can be thought of as a placeholder that JavaScript uses to say "there should be a value here, but there isn't at the moment."

If this reminds you a lot of undefined then this is because they are both "non-value" values, meaning they are similar, but behave slightly differently. For example, if you try to do sums with them: