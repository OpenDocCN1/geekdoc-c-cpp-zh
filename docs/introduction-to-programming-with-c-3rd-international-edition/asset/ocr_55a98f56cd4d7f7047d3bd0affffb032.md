Write a test program that prompts the user to enter a11, a12, a13, a21, a22, a23, a31, a32, a33, for a matrix, and displays its inverse matrix. Here is a sample run:

```
Enter a11, a12, a13, a21, a22, a23, a31, a32, a33: 1 2 3 4 5 5
-2 0.5 0.5
1 -1.5 0.5
```

```
Enter a11, a12, a13, a21, a22, a23, a31, a32, a33: 1 4 2 5 8 2 8 1 8
2.0 -1.875 1.375
0.0 0.25 -0.25
-0.5 0.4375 -0.1875
```

# ***8.19 (Financial tsunami)

Banks loan money to each other. In tough economic times, if a bank goes bankrupt, it may not be able to pay back the loan. A bank's total asset is its current balance plus its loans to other banks. Figure 8.7 is a diagram that shows five banks. The banks' current balances are 25, 125, 175, 75, and 181 million dollars, respectively. The directed edge from node 1 to node 2 indicates that bank 1 loans 40 million dollars to bank 2.

![](bbox=[0.2, 0.43, 0.6, 0.58])

FIGURE 8.7 Banks loan money to each other.

If a bank's total asset is under a certain limit, the bank is unsafe. If a bank is unsafe, the money is borrowed cannot be returned to the lender, and the lender cannot count the loan in its total asset. Consequently, the lender may also be unsafe, if its total asset is under the limit. Write a program to find all unsafe banks. Your program reads the input as follows. It first reads two integers n and limit, where n indicates the number of banks and limit is the minimum asset for keeping a bank safe. It then reads n lines that describe the information for n banks with id from 0 to n-1. The first number in the line is the bank's balance, the second number indicates the number of banks that borrowed money from the bank, and the rest are pairs of two numbers. Each pair describes a borrower. The first number in the pair is the borrower's id and the second is the amount borrowed. Assume that the maximum number of the banks is 100. For example, the input for the five banks in Figure 8.7 is as follows (the limit is 201):

```
5 201
25 2 1 100.5 4 320.5
125 2 2 40 3 85
175 2 0 125 3 75
75 1 0 125
181 1 2 125
```