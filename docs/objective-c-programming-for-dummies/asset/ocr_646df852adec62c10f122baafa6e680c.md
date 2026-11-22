# Listing 9-2 (continued):

```
type = aType;
 amount = @( theAmount );
}
- (NSNumber *) returnAmount {
 return amount;
}
- (transactionType) returnType {
 return type;
}
@end
```

This implements the methods I declared in the interface.

Now that I have created the transaction object that has an amount and know what kind of transaction it is, I can put both cash and charge transactions in the same array and use a switch statement to ensure that the right message is sent to the Budget object.

# Using switch Statements

A switch statement is a kind of control statement. Control statements are used to determine what to do when a certain condition arises. I introduce one of those, the if statement, in Chapter 4. Later in this chapter, in the section “Taking the Leap: Jump Statements,” I introduce you to the balance of those C statements. Although these kinds of statements can be useful in object-oriented programming, you need to be especially careful about how you use them.

For now however, you’ll work with the switch statement.

I want to review the code that you will add that will implement the switch statement:

```
switch ([aTransaction returnType]) {
 case cash:
 [europeBudget spendDollars:
 [aTransaction returnAmount]];
 break;
 case charge:
```