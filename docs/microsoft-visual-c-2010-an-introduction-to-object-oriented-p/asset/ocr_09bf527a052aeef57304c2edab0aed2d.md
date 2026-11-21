![](bbox=[0.1, 0.07, 0.68, 0.46])

Figure 5-15 Output of the LoopingBankBal2 program

When you use a loop within a loop, you should always think of the outer loop as the all-encompassing loop. When you describe the task at hand, you often use the word “each” to refer to the inner loop. For example, if you wanted to output balances for different interest rates each year for ten years, you could appropriately initialize some constants as follows:

```
const double RATE1 = 0.03;
const double RATE2 = 0.07;
const double RATE_INCREASE = 0.01
const int END_YEAR = 10;
```

Then you could use the following nested for loops:

```
for(rate = RATE1; rate <= RATE2; rate += RATE_INCREASE)
    for(year = 1; year <= END_YEAR; ++year)
        Console.WriteLine(bankBal + " * " + rate);
```

However, if you wanted to display balances for years 1 through 10 for each possible interest rate, you would use the following:

```
for(year = 1; year <= END_YEAR; ++year)
    for(rate = RATE1; rate <= RATE2; rate += RATE_INCREASE)
        Console.WriteLine(bankBal + bankBal * rate);
```

In both of these examples, the same 50 values would be displayed— five different interest rates for ten years. However, in the first example,