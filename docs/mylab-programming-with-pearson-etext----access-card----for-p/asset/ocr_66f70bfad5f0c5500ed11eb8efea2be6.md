program, we mean that the variable is local to some function definition. If a variable is local to a function, then you can have another variable with the same name that is declared in the main part of the program or in another function definition, and these will be two different variables, even though they have the same name.

# PROGRAMMING EXAMPLE Experimental Pea Patch

The program in Display 4.11 gives an estimate for the total yield on a small garden plot used to raise an experimental variety of peas. The function est_total returns an estimate of the total number of peas harvested. The function est_total takes three arguments. One argument is the number of pea pods that were harvested. The other two arguments are used to estimate the average number of peas in a pod. Different pea pods contain differing numbers of peas, so the other two arguments to the function are the smallest and the largest number of peas that were found in any one pod. The function est_total averages these two numbers and uses this average as an estimate for the average number of peas in a pod.

# Global Constants and Global Variables

As we noted in Chapter 2, you can and should name constant values using the const modifier. For example, in Display 4.10 we used the following declaration to give the name PI to the constant 3.14159:

```
const double PI = 3.14159;
```

In Display 4.3, we used the const modifier to give a name to the rate of sales tax with the following declaration:

```
const double TAX_RATE = 0.05; //5 percent sales tax
```

As with our variable declarations, we placed these declarations for naming constants inside the body of the functions that used them. This worked out fine because each named constant was used by only one function. However, it can easily happen that more than one function uses a named constant. In that case you can place the declaration for naming a constant at the beginning of your program, outside the body of all the functions and outside the body of the main part of your program. The named constant is then said to be a global named constant and the named constant can be used in any function definition that follows the constant declaration.

Display 4.12 shows a program with an example of a global named constant. The program asks for a radius and then computes both the area of