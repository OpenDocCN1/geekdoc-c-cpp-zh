really executes as

```
```c
while (x > xbig)
   x = 2; /* only this statement is repeated */
++xbig;
```
```

The C compiler can easily detect that there is something wrong with a program fragment in which a closing brace has been omitted in a compound statement. However, the error message noting the symbol's absence may be far from the spot where the brace belongs, and other error messages often appear as a side effect of the omission. When compound statements are nested, the compiler will associate the first closing brace encountered with the innermost structure. Even if it is the terminator for this inner structure that is left out, the compiler may complain about the outer structure. In the example that follows, the body of the `while` statement is missing a brace. However, the compiler will associate the closing brace before `else` with the body of the `while` loop and then proceed to mark the `else` as improper.

```
```c
printf("Experiment successful? (Y/N) ");
scanf("%c", &ans);
if (ans == 'Y') {
   printf("Enter one number per line (Enter $d to quit)\\n ",
      SENT);
   scanf("%d", &data);
   while (data != SENT) {
      sum += data;
      printf("> ");
      scanf("%d", &data);
   } /* <-- missing } */
} else {
   printf("Try it again tomorrow.\\n");
   printf("Now follow correct shutdown procedure.\\n");
}
```
```

Be careful when you use tests for inequality to control the repetition of a loop. The following loop is intended to process all transactions for a bank account while the balance is positive:

```
```c
scanf("%d%lf", &code, &amount);
while (balance != 0.0) {
   ...
   scanf("%d%lf", &code, &amount);
}
```
```

If the bank balance goes from a positive to a negative amount without being exactly 0.0, the loop will not terminate (an infinite loop). This loop is safer:

```
```c
scanf("%d%lf", &code, &amount);
while (balance > 0.0) {
   ...
   scanf("%d%lf", &code, &amount);
}
```
```