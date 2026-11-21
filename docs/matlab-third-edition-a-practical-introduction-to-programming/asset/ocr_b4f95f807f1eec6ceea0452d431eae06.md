```
>> whileposnum
Enter a positive number: -33
OK!
```

As we have seen previously, MATLAB will give an error message if a character is entered rather than a number.

```
>> whileposnum
Enter a positive number: a
Error using input
Undefined function or variable 'a'.
Error in whileposnum (line 4)
inputnum=input('Enter a positive number: ');
Enter a positive number: -4
OK!
```

However, if the character is actually the name of a variable, it will use the value of that variable as the input. For example:

```
>> a = 5;
>> whileposnum
Enter a positive number: a
You entered a 5.
Enter a positive number: -4
OK!
```

If it is desired to store all of the positive numbers that the user enters, we would store them one at a time in a vector. However, as we do not know ahead of time how many elements we will need, we cannot preallocate to the correct size. The two methods of extending a vector one element at a time are shown here. We can start with an empty vector and concatenate each value to the vector, or we can increment an index.

```
numvec = [];
inputnum=input('Enter a positive number: ');
while inputnum > 0
    numvec = [numvec inputnum];
    inputnum = input('Enter a positive number: ');
end
```

```
% OR:
i = 0;
inputnum=input('Enter a positive number: ');
while inputnum > 0
    i = i + 1;
    numvec(i) = inputnum;
    inputnum = input('Enter a positive number: ');
end
```

Keep in mind that this is inefficient and should be avoided if the vector can be preallocated.

> **Note** This example illustrates a very important feature of `while` loops: it is possible that the action will not be executed at all if the value of the condition is false the first time it is evaluated.