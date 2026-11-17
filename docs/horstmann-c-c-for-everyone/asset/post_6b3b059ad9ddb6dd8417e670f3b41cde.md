
## Special Topic 3.4

## Short-Circuit Evaluation of Boolean Operators

![](img/a735f9b626e35f219906b2e4385b73b7_135_0.png)

When the `&&` and `||` operators are computed, evaluation stops as soon as the truth value is determined. When an `&&` is evaluated and the first condition is false, the second condition is not evaluated, because it does not matter what the outcome of the second test is.

> The `&&` and `||` operators are computed using short-circuit evaluation. As soon as the truth value is determined, no further conditions are evaluated.

For example, consider the expression `quantity > 0 && price / quantity < 10`.

Suppose the value of quantity is zero. Then the test `quantity > 0` fails, and the second test is not attempted. That is just as well, because it is illegal to divide by zero.

Similarly, when the first condition of an `||` expression is true, then the remainder is not evaluated since the result must be true.

This process is called *short-circuit evaluation*.

![](img/a735f9b626e35f219906b2e4385b73b7_135_1.png)

> *In a short circuit, electricity travels along the path of least resistance. Similarly, short-circuit evaluation takes the fastest path for computing the result of a Boolean expression.*

## Special Topic 3.5

## De Morgan's Law

![](img/a735f9b626e35f219906b2e4385b73b7_135_2.png)

Humans generally have a hard time comprehending logical conditions with *not* operators applied to *and* or *or* expressions. De Morgan's Law, named after the logician Augustus De Morgan (1806–1871), can be used to simplify these Boolean expressions.

Suppose we want to charge a higher shipping rate if we don't ship within the continental United States.

```
if (!(country == "USA"
    && state != "AK"
    && state != "HI"))
    shipping_charge = 20.00;
```

This test is a little bit complicated, and you have to think carefully through the logic. When it is not true that the country is USA *and* the state is not Alaska *and* the state is not Hawaii, then charge $20.00. Huh? It is not true that some people won't be confused by this code.

The computer doesn't care, but it takes human programmers to write and maintain the code. Therefore, it is useful to know how to simplify a condition.

De Morgan's Law has two forms: one for the negation of an *and* expression and one for the negation of an *or* expression:

```
!(A && B) is the same as !A || !B
!(A || B) is the same as !A && !B
```

> De Morgan's laws tell you how to negate `&&` and `||` conditions.

Pay particular attention to the fact that the *and* and *or* operators are reversed by moving the *not* inward. For example, the negation of "the state is Alaska *or* it is Hawaii",

!(state == "AK" || state == "HI"),
is "the state is not Alaska *and* it is not Hawaii":
!(state == "AK") && !(state == "HI")

That is, of course, the same as

```
state != "AK" && state != "HI"
```

Now apply the law to our shipping charge computation:

```
!(country == "USA" && state != "AK" && state != "HI")
```

is equivalent to

```
!(country == "USA") || !(state != "AK") || !(state != "HI")
```

That yields the simpler test

```
country != "USA" || state == "AK" || state == "HI"
```

To simplify conditions with negations of and or or expressions, it is usually a good idea to apply De Morgan's Law to move the negations to the innermost level.

## 3.8 Application: Input Validation

![](img/a735f9b626e35f219906b2e4385b73b7_136_0.png)

Like a quality control worker, you want to make sure that user input is correct before processing it.

An important application for the if statement is input validation. Whenever your program accepts user input, you need to make sure that the user-supplied values are valid before you use them in your computations. Consider our elevator program. Assume that the elevator panel has buttons labeled 1 through 20 (but not 13). The following are illegal inputs:

- The number 13
- Zero or a negative number
- A number larger than 20
- An input that is not a sequence of digits, such as five

In each of these cases, we will want to give an error message and exit the program.

It is simple to guard against an input of 13:

```
if (floor == 13)
{
  cout << "Error: There is no thirteenth floor." << endl;
  return 1;
}
```

The statement return 1; immediately exits the main function and therefore terminates the program. It is a convention to return with the value 0 if the program completed normally, and with a non-zero value when an error was encountered.

> When reading a value, check that it is within the required range.

Here is how you ensure that the user doesn't enter a number outside the valid range:

```
if (floor <= 0 || floor > 20)
{
    cout << "Error: The floor must be between 1 and 20." << endl;
    return 1;
}
```

However, dealing with an input that is not a valid integer is a more serious problem. When the statement
cin >> floor;
is executed, and the user types in an input that is not an integer (such as five), then the integer variable floor is not set. Instead, the input stream cin is set to a failed state. You call the fail member function to test for that failed state.

```
if (cin.fail())
{
    cout << "Error: Not an integer." << endl;
    return 1;
}
```

> Use the fail function to test whether the input stream has failed.

The order of the if statements is important. You must first test for cin.fail(). After all, if the input failed, no value has been assigned to floor, and it makes no sense to compare it against other values.

Input failure is quite serious in C++. Once input has failed, all subsequent attempts at input will fail as well. You will learn in Chapter 8 how to write programs that are more tolerant of bad input. For now, our goal is simply to detect bad input and to exit the program when it occurs.

Here is the complete elevator program with input validation.

## ch03/elevator2.cpp

```
#include <iostream>

using namespace std;

int main()
{
    int floor;
    cout << "Floor: ";
    cin >> floor;

    // The following statements check various input errors
    // (cin.fail())
    if (cin.fail())
    {
        cout << "Error: Not an integer." << endl;
        return 1;
    }
    if (floor == 13)
    {
        cout << "Error: There is no thirteenth floor." << endl;
        return 1;
    }
    if (floor <= 0 || floor > 20)
    {
        cout << "Error: The floor must be between 1 and 20." << endl;
        return 1;
    }
}
// Now we know that the input is valid
int actual_floor;
if (floor > 13)
{
    actual_floor = floor - 1;
}
else
{
    actual_floor = floor;
}
cout << "The elevator will travel to the actual floor "
     << actual_floor << endl;
return 0;
}
```

## Program Run

Floor: 13
Error: There is no thirteenth floor.

![](img/a735f9b626e35f219906b2e4385b73b7_138_0.png)

- 36. Consider the elevator2.cpp program. What output do you get when the input is
  - a. 100?
  - b. -1?
  - c. 20?
  - d. thirteen?

- 37. Your task is to rewrite the elevator2.cpp program so that there is a single if statement with a complex condition:
if (...)
{
    cout << "Error: Bad input" << endl;
    return 1;
}
What is the condition?

- 38. In the Sherlock Holmes story “The Adventure of the Sussex Vampire”, the inimitable detective uttered these words: “Matilda Briggs was not the name of a young woman, Watson, ... It was a ship which is associated with the giant rat of Sumatra, a story for which the world is not yet prepared.” Over a hundred years later, researchers found giant rats in Western New Guinea, another part of Indonesia.
Suppose you are charged with writing a program that processes rat weights. It contains the statements
double weight;
cout << "Enter weight in kg: ";
cin >> weight;
What input checks should you supply?

![](img/a735f9b626e35f219906b2e4385b73b7_138_1.png)

When processing inputs, you want to reject values that are too large. But how large is too large? These giant rats, found in Western New Guinea, are about five times the size of a city rat.
