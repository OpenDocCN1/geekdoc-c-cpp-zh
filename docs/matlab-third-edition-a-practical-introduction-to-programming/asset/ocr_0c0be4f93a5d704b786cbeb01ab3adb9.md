# 5.1.2 Input in a for Loop

The following script repeats the process of prompting the user for a number, and echo printing the number (which means simply printing it back out). A for loop specifies how many times this is to occur. This is another example in which the loop variable is not used in the action, but, instead, just specifies how many times to repeat the action.

```
forecho.m
% This script loops to repeat the action of
% prompting the user for a number and echo-printing it
for iv = 1:3
    inputnum = input('Enter a number: ');
    fprintf('You entered % .1f\n',inputnum)
end
```

```
>> forecho
Enter a number: 33
You entered 33.0
Enter a number: 1.1
You entered 1.1
Enter a number: 55
You entered 55.0
```

In this example, the loop variable iv iterates through the values 1 through 3, so the action is repeated three times. The action consists of prompting the user for a number and echo printing it with one decimal place.

# 5.1.3 Finding Sums and Products

A very common application of a for loop is to calculate sums and products. For example, instead of just echo printing the numbers that the user enters, we could calculate the sum of the numbers. In order to do this, we need to add each value to a running sum. A running sum keeps changing, as we keep adding to it. First, the sum has to be initialized to 0.

As an example, we will write a function summnums that will sum the n numbers entered by the user; n is an integer argument that is passed to the function. In a function to calculate the sum, we need a loop or iterator variable i and also a variable to store the running sum. In this case we will use the output argument runsum as the running sum. Every time through the loop, the next value that the user enters is added to the value of runsum. This function will return the end result, which is the sum of all of the numbers, stored in the output argument runsum.