# QUICK QUESTION!--CONT'D

```
readnums.m
% Loop until the user enters n positive numbers
n=3;
fprintf('Please enter %d positive numbers\n\n',n)
for i=1:n
    inputnum=input('Enter a positive number: ');
    while inputnum <= 0
        inputnum = input ('Invalid! Enter a positive number: ');
    end
end
fprintf('Thanks, you entered a %.1f \n',inputnum)
end
```

```
>> readnums
Please enter 3 positive numbers
Enter a positive number: 5,2
Thanks, you entered a 5.2
Enter a positive number: 6
Thanks, you entered a 6.0
Enter a positive number: -7.7
Invalid! Enter a positive number: 5
Thanks, you entered a 5.0
```

# Error-checking for integers

Since MATLAB uses the type double by default for all values, to check to make sure that the user has entered an integer, the program has to convert the input value to an integer type (e.g., int32) and then checks to see whether that is equal to the original input. The following examples illustrate the concept.

If the value of the variable num is a real number, converting it to the type int32 will round it, so the result is not the same as the original value.

```
>> num = 3.3;
>> inum = int32(num)
inum =
   3
```

```
>> num == inum
ans =
   0
```

If, on the other hand, the value of the variable num is an integer, converting it to an integer type will not change the value.

```
>> num = 4;
>> inum = int32(num)
inum =
   4
```