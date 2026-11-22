
Here are the steps you took to add the switch statement and loops:

- 1. So that the compiler knows what a Transaction is, you added

  #import "Transaction.h"

- 2. You deleted the following line of code because you don't need it anymore. (You no longer need to set the number of euros. You do that when you create the Transaction.)

  double numberEuros = 100;

- 3. You deleted the old NSNumber transactions and the old europe Transactions array:

  NSNumber *europeDollarTransaction = @100.00;
  NSNumber *europeDollarTransaction2 = @200.00;

  NSMutableArray *europeTransactions = [[NSMutableArray alloc] initWithCapacity:1];
  [europeTransactions addObject: europeDollarTransaction];
  [europeTransactions addObject: europeDollarTransaction2];

- 4. You declared the transactions array (notice that you changed the initial specification of the number of entries from 1 to 10) and created and added the transactions in three different kinds of loops. You cleverly used the counter (n) to vary the transaction amount (n*100).

  NSMutableArray *transactions = [[NSMutableArray alloc] initWithCapacity:10];
  Transaction *aTransaction;
  for (int n = 1; n < 11; n++) {
      aTransaction = [Transaction new];
      [aTransaction createTransaction: n*100 ofType:cash];
      [transactions addObject:aTransaction];
  }

  int n = 1;
  while (n < 3) {
      aTransaction = [Transaction new];
      [aTransaction createTransaction: n*100 ofType:charge];
      [transactions addObject:aTransaction];
      n++;
  }

  do {
      aTransaction = [Transaction new];
      [aTransaction createTransaction:
[transactions addObject:aTransaction];
n++;
} while (n < 3);

Changing the name prepares you for Chapter 10, where you manage all transactions in a single array, regardless of transaction type or destination — which will significantly reduce the complexity of the program. You created a transactions array with the new transactions.

- 5. You changed the type in the enumerator from NSNumber to Transaction to reflect the new object type that is now in the array.

- 6. You replaced

[europeBudget spendDollars:aTransaction];

with the new switch structure:

switch ([aTransaction returnType]) {
    case cash:
        [europeBudget spendDollars:
        [aTransaction returnAmount]];
        break;
    case charge:
        [europeBudget chargeForeignCurrency:
        [aTransaction returnAmount] doubleValue]];
        break;
    default:
        break;
}

- 7. You deleted the following line of code because you don't need it anymore (the chargeForeignCurrency is now in the switch statement):

//[europeBudget chargeForeignCurrency:numberEuros];

## Building the New Application

So that you can admire all the work you've done, it is time to build the application.

Click the Run button on the Project Window toolbar to build and run the application.

You should see the following in the Debugger Console:

Converting 100.00 US dollars into foreign currency leaves $900.00
Charging 100.00 in foreign currency leaves $775.00
Charging 200.00 in foreign currency leaves $525.00
Charging 300.00 in foreign currency leaves $150.00
Converting 100.00 US dollars into foreign currency leaves $1900.00
Charging 100.00 in foreign currency leaves $1750.00

You can find the completed project at the website in the Example 9 folder, which is in the Chapter 9 folder.

## Taking the Leap: Jump Statements

To finish your tour of C coding, I provide the rest of the control statements that are available in Objective-C. You’ll use a few of them, such as break (which you used in switch statements) and return, in your code. You’ll use the rest occasionally (with the exception of the goto statement, which should never use). The rest of the control statements are as follows:

- **break**: Using break, you can leave a loop even if the condition for its end is not fulfilled. It can be used to end an infinite loop or to force it to end before its natural end. Recall that this is how you terminate instruction execution after it starts executing instructions for a given case.
- **continue**: The continue statement causes the program to skip the rest of the loop in the current iteration and jump to the start of the next iteration.
- **return**: The return statement ends a method or function. You used a return statement in main, as well as in your methods. It is included here to remind you that you can include a return statement anywhere in a method or function, bypassing any subsequent instructions in the function (as well as being able to depart in the middle of a loop) to return control to the caller.
- **goto**: The goto statement allows you to make an absolute jump to another point in the program. It is considered evil incarnate by virtually all object-oriented programmers, and more than a few procedural ones. As an object-oriented applications programmer, you should never use it.
- **exit**: The exit statement terminates your program with an exit code. Its prototype is `void exit (int exitcode);`

exit is used by some operating systems and may be used by calling programs. By convention, an exit code of 0 means that the program finished normally, and any other value means that some error or unexpected results happened.

## Knowing the Problems with switch Statements

Although I have achieved my goal of creating a single array of transaction objects for a given country, I still have a way to go if I want to make it possible to have a single array that handles all transaction types for all countries.

For example, if I were to add a country and a returnCountry: method to the transaction, I’d have to add an additional switch structure within each existing case to use the right budget object — makes my head hurt to think about it. And as you can see, my program would become much more complicated as I add more transactions and countries. Whereas this is only one place in this program (so far) that I need to use that kind of logic, in a real program, you could find it all over the place.

In the following code example, I implemented a switch structure to handle different countries, within the switch structure to handle the type of transaction. You can see how easily this will get out of hand:

for (Transaction *aTransaction in transactions) {
    switch ([aTransaction returnType]) {
        case cash:
            switch ([aTransaction returnCountry]) {
                case Europe:
                    [europeBudget spendDollars:
                        [aTransaction returnAmount]];
                    break;
                case England:
                    [englandBudget spendDollars:
                        [aTransaction returnAmount]];
                    break;
            }
            break;
        case charge:
            switch ([aTransaction returnCountry]) {
                case Europe:
                    [europeBudget chargeForeignCurrency:
                        [aTransaction returnAmount]];
                    break;
                case England:
                    [englandBudget chargeForeignCurrency:
                        [aTransaction returnAmount]];
                    break;
            }
            break;
        default:
            break;
    }
}

You can get a much more elegant solution than the switch statement by taking advantage of inheritance and polymorphism. I cover both in Chapter 10.

## Part III

## Walking the Object-Oriented Walk

## The 5th Wave By Rich Tennant

![](img/c8314d682c4965b9dbd970a67d5e0ed1_254_0.png)

> "They're moving on to the memory management section. That should daze and confuse them enough for us to finish changing the tire."

## In this part . . .

You've mastered the instruction set and language features that you need, and now you're ready to start building a real object-oriented program — one whose code you wouldn't be embarrassed to show to your developer friends.

In this part, you focus on what is known as the program architecture. Think of it as analogous to the way an architect designs a building to meet the needs of its occupants. In this case, however, you create something that not only works but also can be extended to easily add new functionality.

I also show you the fundamental application functionality that every program needs to implement — memory management and object initialization. Apple has added a new memory management feature to Objective-C: Automatic Reference Counting. In this part I tell you what you need to know to use this feature in your applications so you devote less work on your app's memory and more time making your app work.
