```
printf("The result of exponent operation is %d", result);
}
```

Does the above-mentioned piece of code produce the intended result?

No, the mentioned piece of code does not produce the correct result. There is no operator in C to find the exponent of a number. The ^ operator is a bitwise XOR operator. Hence, the mentioned piece of code finds 'x bitwise-XOR y' instead of 'x exponent y'.

8. I have read that 'Every statement in C is terminated with a semicolon'. The line number 1 in the given piece of code is terminated with a comma instead of a semicolon. Will this piece of code work? If yes, what would its output be?

```
main()
{
printf("Hello"), //<-line 1
printf("Readers..."); //<-line 2
}
```

As new line characters and comments are ignored during the translation phase by the compiler, the given piece of code:

```
main()
{
printf("Hello"), //<-line 1
printf("Readers..."); //<-line 2
}
```

will be interpreted as

```
main()
{
printf("Hello"), printf("Readers...");
}
```

The interpreted code has only one statement that consists of two comma-separated expressions, i.e. printf("Hello") and printf("Readers..."). As the operands of the comma operator are evaluated in left-to-right order, printf("Hello") is evaluated first followed by printf("Readers..."). Hence, the output of the code would be HelloReaders...

9. From the previous question, I have inferred that semicolons separating two printf functions can be replaced by commas. Is my inference correct?

No. Consider the following piece of code:

```
main()
{
printf("Hello"); printf("Readers...");
}
```

The given piece of code on execution prints HelloReaders... If the semicolons appearing between the printf functions are replaced by commas, the given code becomes

```
main()
{
printf("Hello"), printf("Readers...");
}
```

The resultant code on compilation gives 'Expression syntax error'. This error is due to the fact that two comma operators cannot appear consecutively. There must be an operand in between them. Hence, the drawn inference is not correct.