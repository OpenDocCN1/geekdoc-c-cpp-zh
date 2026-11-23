We will give this outline a bit more detail before translating it into C++ code. We will express this more detailed version of our algorithm in pseudocode. Pseudocode is a mixture of C++ and ordinary English. Pseudocode allows us to make our algorithm precise without worrying about the details of C++ syntax. We can then easily translate our pseudocode into C++ code. In our pseudocode, radius and area will be variables for holding the values indicated by their names.

# Pseudocode for the Function unitprice

```
radius = one half of diameter;
area = π * radius * radius;
return (price/area);
```

That completes our algorithm for unitprice. We are now ready to convert our solutions to subtasks 1 through 5 into a complete C++ program.

# Coding

Coding subtask 1 is routine, so we next consider subtasks 2 and 3. Our program can implement subtasks 2 and 3 by the following two calls to the function unitprice:

```
unitprice_small = unitprice(diameter_small, price_small);
unitprice_large = unitprice(diameter_large, price_large);
```

where unitprice_small and unitprice_large are two variables of type double. One of the benefits of a function definition is that you can have multiple calls to the function in your program. This saves you the trouble of repeating the same (or almost the same) code. But we still must write the code for the function unitprice.

When we translate our pseudocode into C++ code, we obtain the following for the body of the function unitprice:

```
{//Draft of the function body for unitprice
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