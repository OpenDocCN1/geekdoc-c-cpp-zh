to code the loop structure in a form that follows the natural structure of the problem, which is called the *read-until-sentinel pattern*:

```
while (true) {
    Prompt user and read in a value.
    if (value == sentinel) break;
    Process the data value.
}
```

Note that the

```
while (true)
```

line itself seems to introduce an infinite loop because the value of the constant **true** can never become **false**. The only way this program can exit from the loop is by executing the **break** statement inside it. The `AddIntegerList` program in Figure 1-5 uses the read-until-sentinel pattern to compute the sum of a list of integers terminated by the sentinel value 0.

There are other strategies for solving the loop-and-a-half problem, most of which involve copying part of the code outside the loop or introducing additional Boolean variables. Empirical studies have demonstrated that students are more likely to write correct programs if they use a **break** statement to exit from the middle of the loop than if they are forced to use some other strategy. This evidence and my own experience have convinced me that using the read-until-sentinel pattern is the best solution to the loop-and-a-half problem.

# The for statement

One of the most important control statements in C++ is the **for** statement, which is used in situations in which you want to repeat an operation a particular number of times. All modern programming languages have a statement that serves that purpose, but the **for** statement in the C family of languages is especially powerful and is useful in a wide variety of applications.

You have already seen two examples of the **for** loop in the *PowersOfTwo* program earlier in this chapter. The first appeared in the main program, when it cycled through the desired values of the exponent. That loop looked like this:

```
for (int i = 0; i <= limit; i++) {
    cout << "2 to the " << i << " = "
         << raiseToPower(2, i) << endl;
}
```