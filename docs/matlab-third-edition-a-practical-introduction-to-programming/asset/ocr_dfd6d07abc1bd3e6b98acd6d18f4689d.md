The following is a function that accomplishes this and returns the resulting vector. The function receives an input argument n and repeats the process n times. As it is known that the resulting vector will have n elements, the vector can be preallocated.

```
forinputvec.m
function numvec = forinputvec(n)
% forinputvec returns a vector of length n
% It prompts the user and puts n numbers into a vector
% Format: forinputvec(n)
numvec = zeros(1,n);
for iv = 1:n
    inputnum = input('Enter a number: ');
    numvec(iv) = inputnum;
end
end
```

Next is an example of calling this function and storing the resulting vector in a variable called myvec.

```
>> myvec = forinputvec(3)
Enter a number: 44
Enter a number: 2.3
Enter a number: 11
myvec =
   44.0000    2.3000   11.0000
```

It is very important to notice that the loop variable iv is used as the index into the vector.

# QUICK QUESTION!

If you need to just print the sum or average of the numbers that the user enters, would you need to store them in a vector variable?

# Answer

No. You could just add each to a running sum as you read them in a loop.

# QUICK QUESTION!

What if you wanted to calculate how many of the numbers that the user entered were greater than the average?

many were greater than the average (or, alternatively, you could go back and ask the user to enter them again!!).

# Answer

Yes, then you would need to store them in a vector because you would have to go back through them to count how