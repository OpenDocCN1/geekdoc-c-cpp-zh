
## DISPLAY 4.9 Nicely Nested Loops (part 1 of 3)

```
//Determines the total number of green-necked vulture eggs
//counted by all conservationists in the conservation district.
#include <iostream>
using namespace std;


int get_one_total();
//Precondition: User will enter a list of egg counts
//followed by a negative number.
//Postcondition: returns a number equal to the sum of all the egg counts.

int main( )
{
    cout << "This program tallies conservationist reports\n"
        << "on the green-necked vulture.\n"
        << "Each conservationist's report consists of\n"
        << "a list of numbers. Each number is the count of\n"
        << "the eggs observed in one\n"
        << " green-necked vulture nest.\n"
        << "This program then tallies\n"
        << " the total number of eggs.\n";

    int number_of_reports;
    cout << "How many conservationist reports are there? ";
    cin >> number_of_reports;

    int grand_total = 0, subtotal, count;
    for (count = 1; count <= number_of_reports; count++)
    {
        cout << endl << "Enter the report of "
            << "conservationist number " << count << endl;
        subtotal = get_one_total();
        cout << "Total egg count for conservationist "
            << "number " << count << " is "
            << subtotal << endl;
        grand_total = grand_total + subtotal;
    }

    cout << endl << "Total egg count for all reports = "
        << grand_total << endl;

    return 0;
}
```

## DISPLAY 4.9 Nicely Nested Loops (part 2 of 3)

//Uses iostream:
int get_one_total()
{
    int total;
    cout << "Enter the number of eggs in each nest.\n"
         << "Place a negative integer at the end of your list.\n";
    total = 0;
    int next;
    cin >> next;
    while (next >= 0)
    {
        total = total + next;
        cin >> next;
    }
    return total;
}

## Sample Dialogue

This program tallies conservationist reports on the green-necked vulture. Each conservationist's report consists of a list of numbers. Each number is the count of the eggs observed in one green-necked vulture nest. This program then tallies the total number of eggs. How many conservationist reports are there? 3

```
Enter the report of conservationist number 1
Enter the number of eggs in each nest.
Place a negative integer at the end of your list.
1 0 0 2 -1
Total egg count for conservationist number 1 is 3
Enter the report of conservationist number 2
Enter the number of eggs in each nest.
Place a negative integer at the end of your list.
0 3 1 -1
Total egg count for conservationist number 2 is 4
Enter the report of conservationist number 3
Enter the number of eggs in each nest.
```

## DISPLAY 4.9 Nicely Nested Loops (part 3 of 3)

```
Place a negative integer at the end of your list.
-1
Total egg count for conservationist number 3 is 0
Total egg count for all reports = 7
```

## CASE STUDY Buying Pizza

The large “economy” size of an item is not always a better buy than the smaller size. This is particularly true when buying pizzas. Pizza sizes are given as the diameter of the pizza in inches. However, the quantity of pizza is determined by the area of the pizza, and the area is not proportional to the diameter. Most people cannot easily estimate the difference in area between a 10-inch pizza and a 12-inch pizza and so cannot easily determine which size is the best buy—that is, which size has the lowest price per square inch. In this case study we will design a program that compares two sizes of pizza to determine which is the better buy.

## Problem Definition

The precise specification of the program input and output are as follows:

### Input

The input will consist of the diameter in inches and the price for each of two sizes of pizza.

### Output

The output will give the cost per square inch for each of the two sizes of pizza and will tell which is the better buy, that is, which has the lowest cost per square inch. (If they are the same cost per square inch, we will consider the smaller one to be the better buy.)

## Analysis of the Problem

We will use top-down design to divide the task to be solved by our program into the following subtasks:

- Subtask 1: Get the input data for both the small and large pizzas.
- Subtask 2: Compute the price per square inch for the small pizza.
- Subtask 3: Compute the price per square inch for the large pizza.
- Subtask 4: Determine which is the better buy.
- Subtask 5: Output the results.

Notice subtasks 2 and 3. They have two important properties:

- 1. They are exactly the same task. The only difference is that they use different data to do the computation. The only things that change between subtask 2 and subtask 3 are the size of the pizza and its price.
- 2. The result of subtask 2 and the result of subtask 3 are each a single value: the price per square inch of the pizza.

## When to define a function

Whenever a subtask takes some values, such as some numbers, and returns a single value, it is natural to implement the subtask as a function. Whenever two or more such subtasks perform the same computation, they can be implemented as the same function called with different arguments each time it is used. We therefore decide to use a function called unitprice to compute the price per square inch of a pizza. The function declaration and explanatory comment for this function will be as follows:

```
double unitprice(int diameter, double price);
//Returns the price per square inch of a pizza. The formal
//parameter named diameter is the diameter of the pizza in
//inches. The formal parameter named price is the price of
//the pizza.
```

## Algorithm Design

### Subtask 1

Subtask 1 is straightforward. The program will simply ask for the input values and store them in four variables, which we will call diameter_small, diameter_large, price_small, and price_large.

### Subtasks 4 and 5

Subtask 4 is routine. To determine which pizza is the best buy, we just compare the cost per square inch of the two pizzas using the less-than operator. Subtask 5 is a routine output of the results.

### Subtasks 2 and 3

Subtasks 2 and 3 are implemented as calls to the function unitprice. Next, we design the algorithm for this function. The hard part of the algorithm is determining the area of the pizza. Once we know the area, we can easily determine the price per square inch using division, as follows:

```
price/area
```

where area is a variable that holds the area of the pizza. This expression will be the value returned by the function unitprice. But we still need to formulate a method for computing the area of the pizza.

A pizza is basically a circle (made up of bread, cheese, sauce, and so forth). The area of a circle (and hence of a pizza) is πr², where r is the radius of the circle and π is the number called “pi,” which is approximately equal to 3.14159. The radius is one half of the diameter.

The algorithm for the function unitprice can be outlined as follows:

### Algorithm Outline for the Function unitprice

- 1. Compute the radius of the pizza.
- 2. Compute the area of the pizza using the formula πr².
- 3. Return the value of the expression (price/area).

We will give this outline a bit more detail before translating it into C++ code. We will express this more detailed version of our algorithm in pseudocode. Pseudocode is a mixture of C++ and ordinary English. Pseudocode allows us to make our algorithm precise without worrying about the details of C++ syntax. We can then easily translate our pseudocode into C++ code. In our pseudocode, radius and area will be variables for holding the values indicated by their names.

### Pseudocode for the Function unitprice

```
radius = one half of diameter;
area = π * radius * radius;
return (price/area);
```

That completes our algorithm for unitprice. We are now ready to convert our solutions to subtasks 1 through 5 into a complete C++ program.

## Coding

Coding subtask 1 is routine, so we next consider subtasks 2 and 3. Our program can implement subtasks 2 and 3 by the following two calls to the function unitprice:

```
unitprice_small = unitprice(diameter_small, price_small);
unitprice_large = unitprice(diameter_large, price_large);
```

where unitprice_small and unitprice_large are two variables of type double. One of the benefits of a function definition is that you can have multiple calls to the function in your program. This saves you the trouble of repeating the same (or almost the same) code. But we still must write the code for the function unitprice.

When we translate our pseudocode into C++ code, we obtain the following for the body of the function unitprice:

```
{//First draft of the function body for unitprice
const double PI = 3.14159;
double radius, area;
radius = diameter/2;
area = PI * radius * radius;
return (price/area);
}
```

Notice that we made PI a named constant using the modifier const. Also, notice the following line from the code:

```
radius = diameter/2;
```

This is just a simple division by 2, and you might think that nothing could be more routine. Yet, as written, this line contains a serious mistake. We want the division to produce the radius of the pizza including any fraction.
