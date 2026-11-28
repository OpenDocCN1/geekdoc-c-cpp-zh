| n | \(\left(1 + \frac{1}{n}\right)^n \) |
|---|---|
| 1 | 2 |
| 10 | 2.59374246 |
| 100 | 2.704813829 |
| 1,000 | 2.716923932 |
| 10,000 | 2.718145927 |
| 100,000 | 2.718268237 |
| 1,000,000 | 2.718280469 |
| 10,000,000 | 2.718281693 |
| 100,000,000 | 2.718281815 |
| 1,000,000,000 | 2.718281827 |

( Cengage Learning 2013

Mathematicians have been able to prove that as the value of \(n\) gets larger, the value of \(\left(1 + \frac{1}{n}\right)^n\) also continues to get larger, but has a limit on how large it can get. This limit is such a special number that it has been given its own symbol, \(e\). The first nine digits of \(e\) are the same ones that we got in the previous table, 2.71828182.

As we will see later in this section, the number \(e\) is a very important number. Some calculators have two special numbers marked on them—\(\pi\) and \(e\). Later in this section, we will need to determine values for the exponential function \(f(x) = e^x\). Both the calculator and the computer can be used to find these values.

# ## FINDING \(e^x\) WITH A CALCULATOR

Some calculators have an \(e^x\) key. If you want to determine \(e^5\), use this method.

| PRESS | DISPLAY |
|---|---|
| 2nd \(e^x\) 5 ENTER | 148.4131591 |

# ## FINDING \(e^x\) WITH A SPREADSHEET

On a spreadsheet, EXP() returns \(e\) raised to the power of the number in parentheses. For example, Figure 12.6 shows the value of \(e^5\) in Cell A2.

![](bbox=[0.08, 0.49, 0.2, 0.57])

# ## BUSINESS AND FINANCE

Let's return to a problem involving compound interest. In Section 12.1, we learned that if a certain principal amount \(P\) is invested and interest is compounded \(k\) times a year at an interest rate of \(r\), the amount after \(t\) year would be

```
\( S = P \left(1 + \frac{r}{k}\right)^{kt} \)
```

If we let \(n = \frac{k}{r}\), then \(k = nr\), and this formula becomes

```
\( S = P \left(1 + \frac{r}{nr}\right)^{nrt} \)
\( = P \left[ \left(1 + \frac{1}{n}\right)^n \right]^{rt} \)
```

Now, if interest is compounded continuously, then the expression inside the brackets, \(\left(1 + \frac{1}{n}\right)^n\), is equal to the number represented by \(e\). So, the amount accumulated after \(t\) year at the interest rate of \(r\) would be

```
\( S = Pe^{rt} \)
```