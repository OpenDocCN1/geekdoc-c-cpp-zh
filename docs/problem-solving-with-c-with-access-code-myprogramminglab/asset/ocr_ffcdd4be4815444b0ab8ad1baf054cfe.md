yield the following output:

```
The value of n is changed to 2
The value of m is changed to 6
```

And now you know where the “+” came from in the name “C++.”

Increment and decrement statements are often used in loops. For example, we used the following statement in the while loop in Display 2.11:

```
count_down = count_down - 1;
```

However, most experienced C++ programmers would use the decrement operator rather than the assignment statement, so the entire while loop would read as follows:

```
while (count_down > 0)
{
    cout << "Hello ";
    count_down--;
}
```

# PROGRAMMING EXAMPLE Charge Card Balance

Suppose you have a bank charge card with a balance owed of $50 and suppose the bank charges you 2% per month interest. How many months can you let pass without making any payments before your balance owed will exceed $100? One way to solve this problem is to simply read each monthly statement and count the number of months that go by until your balance reaches $100 or more. Better still, you can calculate the monthly balance with a program rather than waiting for the statements to arrive. In this way you will obtain an answer without having to wait so long (and without endangering your credit rating).

After one month the balance would be $50 plus 2% of $50, which is $51.

After two months the balance would be $51 plus 2% of $51, which is $52.02.

After three months the balance would be $52.02 plus 2% of $52.02, and so on. In general, each month the balance increases by 2%. The program could keep track of the balance by storing it in a variable called balance. The change in the value of balance for one month can be calculated as follows:

```
balance = balance + 0.02 * balance ;
```

If we repeat this action until the value of balance reaches (or exceeds) 100.00 and we count the number of repetitions, then we will know the number of months it will take for the balance to reach 100.00. To do this, we need another variable to count the number of times the balance is changed. Let us call this new variable count. The final body of our while loop will thus contain the following statements: