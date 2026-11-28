# Program 8-4 (continued)

```
30  cout << "\nHere are the numbers now in array A: ";
31  for (int count = 0; count < 3; count++)
32      cout << A[count] << " ";
33
34  cout << "\n\nArray A's values were overwritten by \n"
35      << "the values that did not fit in Array B.\n";
36
37  return 0;
}
```

# Program Output

Here are the original numbers in 3-element array A: 1 1 1
Now I'm storing 7 numbers in 3-element array B.
If you see this message, the computer did not crash.
Here are the 7 numbers in array B : 5 5 5 5 5 5 5
Here are the numbers now in array A: 5 5 5
Array A's values were overwritten by
the values that did not fit in Array B.

Let's look more closely at what occurred. Notice that array A started out with the values 1, 1, 1, but ended up with the values 5, 5, 5. This occurred because the loop in lines 21 and 22 of the program stored the value 5 in seven array B elements, even though array B only had enough memory assigned to it to store three values. The rest of the values were stored in adjacent memory locations that did not belong to array B. In this case, some of them belonged to array A, so its contents were overwritten and destroyed. Figure 8-8 illustrates this.

# Figure 8-8

![](bbox=[0.12, 0.58, 0.88, 0.94])