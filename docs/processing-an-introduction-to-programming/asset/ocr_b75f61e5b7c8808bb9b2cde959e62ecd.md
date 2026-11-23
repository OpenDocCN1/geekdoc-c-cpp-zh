For example, if we wish to have an int value from 1 to 6 to display in the console, we can use the int() function for this purpose. For this we can write

```
float randomValue;
randomValue = random(1, 7);

int roll;
roll = int(randomValue);

println("Roll: " + roll);
```

Each time that we run this program, a random integer from 1 to 6 is output to the console:

```
Roll: 3
```

We can create a shorter version of this program if we nest the call to the random() function inside call to the int() function. In this case, our program becomes

```
int roll;
roll = int( random(1, 7) );

println("Roll: " + roll);
```

When we run this modified version of the program, we still see a random integer from 1 to 6 displayed in the console:

```
Roll: 5
```

This nested technique for generating a random integer will be used often in this book. Save this Roll program. We will return to this example later in this book.

# int() and random() Example: Random Side Length for a Square

Let's return to our Square program from earlier in this chapter. It currently consists of the following:

```
size(200, 200);

int side;
side = 150;

rect(0, 0, side, side);
println("Side length of square: " + side);

float area;
area = pow(side, 2);
println("Area of square: " + area);
```