# The basics

Even though there are not that many new ideas here, there is a lot to understand in this chapter. This is also the most important chapter in this book. Everything that follows has to assume that you understand how to use and declare variables and constants. Now, try the examples and exercises ...

![](bbox=[0.25, 0.19, 0.75, 0.38])

# Example 1 – Mr Martinmere's reserve poser

Mr Martinmere wants a computer program to help him keep details of the birds living on the reserve. He wants to know how many birds there are in total and what percentages are ducks and coots; on the reserve at the moment there are many ducks and many coots. What variables might his program use?

Taking things one at a time, the program will need variables for the total number of ducks and the total number of coots and, perhaps, the total number of birds. These values are all integers, but we will have to remember that the percentages will most likely be floating-point numbers.

Some of the variable declarations might look like this:

```
```
int numDucks;
int numCoots;
int numBirds;
```
```

In the program itself there would be a line that calculated the total number of birds at the reserve:

```
```
numBirds = numDucks + numCoots;
```
```

There would also need to be statements to calculate the percentages of ducks and coots, given the total number of birds at the reserve. It would be prudent to include some variables to store these percentages!

```
```
double duckPercentage;
duckPercentage = (double) numDucks / numBirds * 100;
```
```

It would also be reasonable to have a variable cootPercentage, along the same lines as duckPercentage, but since we are only counting ducks and coots, it makes sense in this case to calculate the percentage of coots as:

```
```
100.0 - duckPercentage;
```
```