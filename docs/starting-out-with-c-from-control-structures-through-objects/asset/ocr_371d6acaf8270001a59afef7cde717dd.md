```
/***************************************************************
 * Definition of getNumber. The parameter, input, is a pointer. *
 * This function asks the user for a number. The value entered  *
 * is stored in the variable pointed to by input.               *
 ***************************************************************/
void getNumber(int *input)
{
   cout << "Enter an integer number: ";
   cin >> *input;
}

/***************************************************************
 * Definition of doubleValue. The parameter, val, is a pointer. *
 * This function multiplies the variable pointed to by val by   *
 * two.                                                         *
 ***************************************************************/
void doubleValue(int *val)
{
   *val *= 2;
}
```

**Program Output with Example Input Shown in Bold**
Enter an integer number: **10** [Enter]
That value doubled is 20

Program 9-11 has two functions that use pointers as parameters. Notice the function prototypes:

```
void getNumber(int *);
void doubleValue(int *);
```

Each one uses the notation int * to indicate the parameter is a pointer to an int. As with all other types of parameters, it isn't necessary to specify the name of the variable in the prototype. The * is required, though.

The getNumber function asks the user to enter an integer value. The following cin statement, in line 34, stores the value entered by the user in memory:

```
cin >> *input;
```

The indirection operator causes the value entered by the user to be stored, not in input, but in the variable pointed to by input.

> **WARNING!** It's critical that the indirection operator be used in the statement above. Without it, cin would store the value entered by the user in input, as if the value were an address. If this happens, input will no longer point to the number variable in function main. Subsequent use of the pointer will result in erroneous, if not disastrous, results.