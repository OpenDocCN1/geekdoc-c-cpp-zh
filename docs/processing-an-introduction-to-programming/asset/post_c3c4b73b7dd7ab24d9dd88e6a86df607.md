
## Using the while Statement: Gift Card Simulation

Let's write a program to simulate the use of a $10 gift card at an ice cream shop that sells single, double, and triple cones at the price of $1 per scoop.

![](img/d1536b76dc9068b304a24b0563beff53_305_0.png)

Select File > New to start a new program. Save this program as GiftCard.

![](img/d1536b76dc9068b304a24b0563beff53_305_1.png)

We'll need a variable to keep track of the balance on the card:

```
int balance;
```

We'll also need a variable to keep track of the amount of the current expense:

```
int expense;
```

We need to initialize these two variables. We'll start with an opening balance of $10 on the gift card. The initial expense amount will be $0.

```
balance = 10;
expense = 0;
```

Next, let's add a call to the println() function to display the opening balance:

```
println("Opening balance: $" + balance);
```

Thus, our program is currently

```
int balance;
int expense;

balance = 10;
expense = 0;

println("Opening balance: $" + balance);
```

When we run this program, it displays the opening balance in the console:

```
Opening balance: $10
```

Now, let's add statements to simulate the buying of an ice cream cone. First, we'll add a statement that will pick at random an expense (in whole dollars) from $1 to $3 to simulate the choice of a size of ice cream cone (single scoop, double scoop, or triple scoop) and will store this expense in the expense variable:

```
int balance;
int expense;

balance = 10;
expense = 0;

println("Opening balance: $" + balance);

expense = int( random(1, 4) );
```

For example, if the randomly chosen expense is 2 for a double cone, we can visualize the result of this statement as

![](img/d1536b76dc9068b304a24b0563beff53_306_0.png)

Next, we'll add a statement to update the gift card balance by subtracting the current expense:

```
int balance;
int expense;

balance = 10;
expense = 0;

println("Opening balance: $" + balance);

expense = int( random(1, 4) );

balance = balance - expense;
```

Once again, the assignment statement we've added is a little unusual in that the same variable name appears on both sides of the assignment operator (=):

```
balance = balance - expense;
```

Let’s take a closer look at the effect of this statement. As always, any *expression* on the right-hand side of the assignment operator (=) is always evaluated first:

```
balance = balance - expense;
```

Again, you may prefer to put a pair of parentheses around the expression on the right-hand side of the assignment operator if you find this makes this assignment statement easier to understand:

```
balance = (balance - expense);
```

When this expression is evaluated, a copy of the value currently stored in the `balance` variable is retrieved. We can visualize this as

![](img/d1536b76dc9068b304a24b0563beff53_307_0.png)

A copy of the value currently stored in the `expense` variable is also retrieved. We can visualize this as

![](img/d1536b76dc9068b304a24b0563beff53_307_1.png)

These retrieved values can now be used in the subtraction operation. We can visualize this operation as

```
balance = [10 - 2]:
```

The subtraction operation is then performed, producing a result. We can visualize the result of this operation as

```
balance = [8]:
```

Now that the evaluation of the expression on the right-hand side of the assignment statement is complete, the result can be stored in the variable on the left-hand side. Thus, in this particular case, the result becomes the new value of the `balance` variable. We can visualize this assignment operation as

![](img/d1536b76dc9068b304a24b0563beff53_307_2.png)

And we can visualize the result of this assignment operation as

![](img/d1536b76dc9068b304a24b0563beff53_308_0.png)

Next, let's add a statement that simply outputs both the expense and the new balance to the console:

```
int balance;
int expense;

balance = 10;
expense = 0;

println("Opening balance: $" + balance);

expense = int( random(1, 4) );
balance = balance - expense;
println("expense: $" + expense + " amount remaining: $" + balance);
```

When we run this program, we see that the output to the console displays both the opening gift card balance and the resulting balance after buying one ice cream cone:

```
Opening balance: $10
expense: $2 amount remaining: $8
```

For our simulation, we want to continue to perform the last three statements of our program, as long as the balance is above $0. Thus, we will put these statements in the body of a while statement:

```
int balance;
int expense;

balance = 10;
expense = 0;

println("Opening balance: $" + balance);

while (balance > 0)
{
  expense = int( random(1, 4) );
  balance = balance - expense;
  println("expense: $" + expense + " amount remaining: $" + balance );
}
```

The statements in the body of this while loop will now continue to be performed as long as the balance is greater than $0.

Let's add a statement after the while loop so that when the balance becomes less than or equal to $0, a message will be displayed in the console announcing that the gift card is used up:

```
int balance;
int expense;

balance = 10;
expense = 0;

println("Opening balance: $" + balance);

while (balance > 0)
{
expense = int( random(1, 4) );
balance = balance - expense;
println("expense: $" + expense + " amount remaining: $" + balance );
}

println("Gift card is used up.");
```

When we run this program, simulations of transactions using the gift card are now displayed in the console until the gift card is used up. Sometimes, this means that the ending balance is $0:

```
Opening balance: $10
expense: $3 amount remaining: $7
expense: $3 amount remaining: $4
expense: $2 amount remaining: $2
expense: $2 amount remaining: $0
Gift card is used up.
```

Other times, the ending balance is less than $0:

```
Opening balance: $10
expense: $1 amount remaining: $9
expense: $2 amount remaining: $7
expense: $3 amount remaining: $4
expense: $2 amount remaining: $2
expense: $3 amount remaining: $-1
Gift card is used up.
```

Whenever the ending balance is negative (less than $0), this means that the customer still owes some money, in addition to the amount that was left on the gift card. To clarify this, we can add a statement that will display an appropriate message in the console:

```
int balance;
int expense;
balance = 10;
expense = 0;
println("Opening balance: $" + balance);
while (balance > 0)
{
  expense = int( random(1, 4) );
  balance = balance - expense;
  println("expense: $" + expense + " amount remaining: $" + balance);
}
println("Gift card is used up.");
println("Amount customer still owes: $" + -(balance) );
```

Notice that we simply use a minus sign (-) to change the negative value of the balance variable to a positive value.

```
println("Amount customer still owes: $" + -(balance) );
```

This is sometimes called the unary minus operator, which we are allowed to use in Processing. Now, when we run this program and the ending balance is below $0, a message is displayed regarding the amount that the customer still owes:

```
Opening balance: $10
expense: $1 amount remaining: $9
expense: $2 amount remaining: $7
expense: $3 amount remaining: $4
expense: $2 amount remaining: $2
expense: $1 amount remaining: $1
expense: $2 amount remaining: $-1
Gift card is used up.
Amount customer still owes: $1
```

Having console output each time the statements in the body of a while loop are performed helps to clarify the looping action that is taking place. Such console output is known as tracing a loop, and it is a good programming habit when working with loops. Such output can greatly simplify the process of determining whether a loop is working correctly and, if not, what changes in the loop are required. Save and close the GiftCard program.

- An alternative would be to use Processing's abs() function, which returns the absolute value of the given argument: println("Amount customer still owes: $" + abs(balance) );.
