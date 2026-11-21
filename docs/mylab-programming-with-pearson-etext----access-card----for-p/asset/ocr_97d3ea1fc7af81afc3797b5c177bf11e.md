to constants of type `int` does not give you any additional power. You can use 9.0 instead of `static_cast<double>(9)` when you want to convert 9 to a value of type `double`. However, if the division involves only variables, then type casting may be your only sensible alternative. Using type casting, we can rewrite our earlier example so that the variable `candy_per_person` receives the correct value of 4.5, instead of 4.0; in order to do this, the only change we need is the replacement of `total_candy` with `static_cast<double>(total_candy)`, as shown in what follows:

```
int total_candy, number_of_people;
double candy_per_person;
<The program somehow sets the value of total_candy to 9
and the value of number_of_people to 2.
It does not matter how the program does this>
candy_per_person =
static_cast<double>(total_candy)/number_of_people;
```

Notice the placement of parentheses in the type casting used in the code. You want to do the type casting before the division so that the division operator is working on a value of type `double`. If you wait until after the division is completed, then the digits after the decimal point are already lost. If you mistakenly use the following for the last line of the previous code, then the value of `candy_per_person` will be 4.0, not 4.5.

```
candy_per_person =
static_cast<double>(total_candy/number_of_people); //WRONG!
```

# A Function to Convert from int to double

The notation `static_cast<double>` can be used as a predefined function and will convert a value of some other type to a value of type `double`. For example, `static_cast<double>(2)` returns 2.0. This is called type casting. (Type casting can be done with types other than `double`, but until later in this book, we will do type casting only with the type `double`.)

# SYNTAX

```
static_cast<double>(Expression_of_Type_int)
```

# EXAMPLE

```
int total_pot, number_of_winners;
double your_winnings;
. . .
your_winnings =
static_cast<double>(total_pot)/number_of_winners;
```