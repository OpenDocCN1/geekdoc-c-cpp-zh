+   R9.4 What is the public interface of a class? How does it differ from the implementation of a class?

+   R9.5 Consider the data representation of a cash register that keeps track of sales tax in Section 9.8. Instead of tracking the taxable total, track the total sales tax. Redo the walkthrough with this change.

+   R9.6 Suppose the CashRegister needs to support method undo() that undoes the addition of the preceding item. This enables a cashier to quickly undo a mistake. What instance variables should you add to the CashRegister class to support this modification?

+   R9.7 What is a mutator method? What is an accessor method?

+   R9.8 What is a constructor?

+   R9.9 How many constructors can a class have? Can you have a class with no constructors?

+   R9.10 Using the object tracing technique described in Section 9.8, trace the program at the end of Section 9.7.

+   R9.11 Using the object tracing technique described in Section 9.8, trace the program in Worked Example 9.1.

+   R9.12 Design a modification of the BankAccount class in Worked Example 9.1 in which the first five transactions per month are free and a $1 fee is charged for every additional transaction. Provide a method that deducts the fee at the end of a month. What additional instance variables do you need? Using the object tracing technique described in Section 9.8, trace a scenario that shows how the fees are computed over two months.

+   R9.13 Instance variables should be “hidden” by using an underscore as the first character of their names, but they aren’t hidden very well at all. What happens in Python when you try accessing an instance variable of a class from somewhere other than a method of the class?

+   R9.14 You can read the _itemCount instance variable of the CashRegister class with the get-Count accessor method. Should there be a setCount mutator method to change it? Explain why or why not.

+   R9.15 What is the self reference? Why would you use it?

+   R9.16 What is the difference between the number zero, the None reference, the value False, and the empty string?

# PROGRAMMING EXERCISES

+   P9.1 We want to add a button to the tally counter in Section 9.2 that allows an operator to undo an accidental button click. Provide a method def undo(self) that simulates such a button. As an added precaution, make sure that the operator cannot click the undo button more often than the count button.