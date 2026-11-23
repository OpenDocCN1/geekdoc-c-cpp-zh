# # DISPLAY 5.8 Function Calling Another Function (part 2 of 2)

```
void order(int& n1, int& n2)
{
    if (n1 > n2)
        swap_values(n1, n2);
}
//Uses istream:
void give_results(int output1, int output2)
{
    using namespace std;
    cout << "In increasing order the numbers are: "
         << output1 << " " << output2 << endl;
}
```

# ## Sample Dialogue

```
Enter two integers: 10 5
In increasing order the numbers are: 5 10
```

# ## Preconditions and Postconditions

One good way to write a function declaration comment is to break it down into two kinds of information, called a precondition and a postcondition. The precondition states what is assumed to be true when the function is called. The function should not be used and cannot be expected to perform correctly unless the precondition holds. The postcondition describes the effect of the function call; that is, the postcondition tells what will be true after the function is executed in a situation in which the precondition holds. For a function that returns a value, the postcondition will describe the value returned by the function. For a function that changes the value of some argument variables, the postcondition will describe all the changes made to the values of the arguments.

For example, the function declaration comment for the function swap_values shown in Display 5.8 can be put into this format as follows:

```
void swap_values(int& variable1, int& variable2);
//Precondition: variable1 and variable2 have been given
//values.
//Postcondition: The values of variable1 and variable2
//have been interchanged.
```

The comment for the function celsius from Display 5.2 can be put into this format as follows:

```
double celsius(double fahrenheit);
//Precondition: fahrenheit is a temperature expressed
```