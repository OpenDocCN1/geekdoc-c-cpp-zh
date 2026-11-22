The methods and instance variables you declared in this class will enable you to do the following:

+   1. `createWithCountry:andBudget:withExchangeRate:`’s arguments will enable you to initialize a new `Destination` with the country you are headed to (as you can see, as you factor the code, I have you add additional functionality that you can use), the amount you want to budget, and the current exchange rate.

+   2. Create the Budget object previously created in `main`. This was the first goal in the section “Get out of/into main.”

+   3. Create and manage a `Transaction` array. This supports the second goal in the section “Get out of/into main,” earlier in this chapter.

+   4. Enable `main` (the controller surrogate) to send transaction amounts to the `Destination` object (by sending the `spendCash:` and `charge CreditCard:` messages). The `Destination` object can then, in turn, create and manage the appropriate `Transaction` objects and send them the `spend:` message. This was the balance of the second goal in the section “Get out of/into main.”

+   5. Enable the `main` (by sending the `leftToSpend`) method to ask the model for the information it needs to deliver to the surrogate user interface. This displays how much money remains in the budget.

Notice the instance variables that reference other objects — the `transactions` array and `theBudget`. This is a model for what makes a composite object and how it gets its work done — using other objects to distribute the work.

Object-oriented programmers like to think of composite objects like `Destination` as having a “has a” relationship to their parts. The destination “has a” budget, for example.

Now, it’s time to take a look at how to implement these methods.

# Implementing the methods

Enter the bold code in Listing 11-3 into the `Destination.m` file.

![](bbox=[0.04, 0.58, 0.12, 0.66])