```
}
```

The function does not change the actual value of the argument, it just returns another string that happens to be the argument written backwards:

```
const message = 'Hello JavaScript';
reverse(message);
<< 'tpircSavaJ olleH'

message // hasn't changed
<< 'Hello JavaScript'
```

This is an example of a non-destructive data transformation, as the value stored in the variable, message, remains the same after it's been passed through the function as an argument.

One point to note is that using const to declare variables will help to avoid destructive data transformations. This is because any variables that are assigned to primitive values using const cannot be changed (although variables that are assigned to non-primitive objects using const can still be mutated, so it's not a complete solution).

Let's take a look at how not to write a pure function. The next example shows an impure function that returns the value of adding two values together:

```
let number = 42;
let result = 0;

function impureAdd(x) {
  result = number + x;
}

impureAdd(10);
result;
<< 52
```