
## Understand instance variables and method implementations of a simple class.

- An object's instance variables store the data required for executing its methods.
- Each object of a class has its own set of instance variables.
- A method can access the instance variables of the object on which it acts.

![](img/750b92790cdabe8df976962ba8bc905d_518_0.png)

## Write method headers that describe the public interface of a class.

![](img/750b92790cdabe8df976962ba8bc905d_518_1.png)

- You can use method headers and method comments to specify the public interface of a class.
- A mutator method changes the object on which it operates.
- An accessor method does not change the object on which it operates.

## Choose an appropriate data representation for a class.

![](img/750b92790cdabe8df976962ba8bc905d_518_2.png)

- For each accessor method, an object must either store the result or the data necessary to compute the result.
- Commonly, there is more than one way of representing the data of an object, and you must make a choice.
- Be sure that your data representation supports method calls in any order.

## Design and implement constructors.

![](img/750b92790cdabe8df976962ba8bc905d_518_3.png)

- A constructor initializes the instance variables of an object.
- The constructor is automatically called when an object is created.
- The constructor is defined using the special method name __init__.
- Default arguments can be used with a constructor to provide different ways of creating an object.

## Provide the implementation of instance methods for a class.

![](img/750b92790cdabe8df976962ba8bc905d_518_4.png)

- The object on which a method is applied is automatically passed to the self parameter variable of the method.
- In a method, you access instance variables through the self parameter variable.
- A class variable belongs to the class, not to any instance of the class.

## Write tests that verify that a class works correctly.

- A unit test verifies that a class works correctly in isolation, outside a complete program.
- To test a class, use an environment for interactive testing, or write a tester class to execute test instructions.
- Determining the expected result in advance is an important part of testing.

![](img/750b92790cdabe8df976962ba8bc905d_518_5.png)

## Use the technique of object tracing for visualizing object behavior.

- Write the methods on the front of a card, and the instance variables on the back.
- Update the values of the instance variables when a mutator method is called.

## Use patterns to design the data representation of a class.

- An instance variable for the total is updated in methods that increase or decrease the total amount.
- A counter that counts events is incremented in methods that correspond to the events.
- An object can collect other objects in a list.
- An object property can be accessed with a getter method and changed with a setter method.
- If your object can have one of several states that affect the behavior, supply an instance variable for the current state.
- To model a moving object, you need to store and update its position.

![](img/750b92790cdabe8df976962ba8bc905d_519_0.png)

## Describe the behavior of object references.

- An object reference specifies the location of an object.
- Multiple object variables can contain references to the same object.
- Use the is and is not operators to test whether two variables are aliases.
- The None reference refers to no object.

![](img/750b92790cdabe8df976962ba8bc905d_519_1.png)

## Define special methods to allow class users to use operators with objects.

- To use a standard operator with objects, define the corresponding special method.
- Define the special __repr__ method to create a string representation of an object.

![](img/750b92790cdabe8df976962ba8bc905d_519_2.png)

## REVIEW QUESTIONS

- R9.1 What is encapsulation? Why is it useful?

- R9.2 What values are returned by the calls reg1.getCount(), reg1.getTotal(), reg2.getCount(), and reg2.getTotal() after these statements?

```
reg1 = CashRegister()
reg1.addItem(3.25)
reg1.addItem(1.95)
reg2 = CashRegister()
reg2.addItem(3.25)
reg2.clear()
```

- R9.3 Consider the Menu class in How To 9.1 on page 463. What is displayed when the following calls are executed?

```
simpleMenu = Menu()
simpleMenu.addOption("Ok")
simpleMenu.addOption("Cancel")
response = simpleMenu.getInput()
```

- R9.4 What is the public interface of a class? How does it differ from the implementation of a class?

- R9.5 Consider the data representation of a cash register that keeps track of sales tax in Section 9.8. Instead of tracking the taxable total, track the total sales tax. Redo the walkthrough with this change.

- R9.6 Suppose the CashRegister needs to support method undo() that undoes the addition of the preceding item. This enables a cashier to quickly undo a mistake. What instance variables should you add to the CashRegister class to support this modification?

- R9.7 What is a mutator method? What is an accessor method?

- R9.8 What is a constructor?

- R9.9 How many constructors can a class have? Can you have a class with no constructors?

- R9.10 Using the object tracing technique described in Section 9.8, trace the program at the end of Section 9.7.

- R9.11 Using the object tracing technique described in Section 9.8, trace the program in Worked Example 9.1.

- R9.12 Design a modification of the BankAccount class in Worked Example 9.1 in which the first five transactions per month are free and a $1 fee is charged for every additional transaction. Provide a method that deducts the fee at the end of a month. What additional instance variables do you need? Using the object tracing technique described in Section 9.8, trace a scenario that shows how the fees are computed over two months.

- R9.13 Instance variables should be “hidden” by using an underscore as the first character of their names, but they aren’t hidden very well at all. What happens in Python when you try accessing an instance variable of a class from somewhere other than a method of the class?

- R9.14 You can read the _itemCount instance variable of the CashRegister class with the getCount accessor method. Should there be a setCount mutator method to change it? Explain why or why not.

- R9.15 What is the self reference? Why would you use it?

- R9.16 What is the difference between the number zero, the None reference, the value False, and the empty string?

## PROGRAMMING EXERCISES

- P9.1 We want to add a button to the tally counter in Section 9.2 that allows an operator to undo an accidental button click. Provide a method def undo(self) that simulates such a button. As an added precaution, make sure that the operator cannot click the undo button more often than the count button.

- **P9.2** Simulate a tally counter that can be used to admit a limited number of people. First, the limit is set with a call `def setLimit(self, maximum)` If the count button is clicked more often than the limit, simulate an alarm by printing out a message "Limit exceeded".

- **P9.3** Reimplement the Menu class so that it stores all menu items in one long string. Hint: Keep a separate counter for the number of options. When a new option is added, append the option count, the option, and a newline character.

- **P9.4** Implement a class Address. An address has a house number, a street, an optional apartment number, a city, a state, and a postal code. Define the constructor such that an object can be created in one of two ways: with an apartment number or without. Supply a print method that prints the address with the street on one line and the city, state, and postal code on the next line. Supply a method `def comesBefore(self, other)` that tests whether this address comes before another when compared by postal code.

- **P9.5** Implement a class SodaCan with methods `getSurfaceArea()` and `getVolume()`. In the constructor, supply the height and radius of the can.

![](img/750b92790cdabe8df976962ba8bc905d_521_0.png)

- **P9.6** Implement a class Car with the following properties. A car has a certain fuel efficiency (measured in miles/gallon) and a certain amount of fuel in the gas tank. The efficiency is specified in the constructor, and the initial fuel level is 0. Supply a method drive that simulates driving the car for a certain distance, reducing the fuel level in the gas tank, and methods getGasLevel, to return the current fuel level, and addGas, to tank up. Sample usage:

```
myHybrid = Car(50) # 50 miles per gallon
myHybrid.addGas(20) # Tank 20 gallons
myHybrid.drive(100) # Drive 100 miles
print(myHybrid.getGasLevel()) # Print fuel remaining
```

- **P9.7** Implement a class Student. For the purpose of this exercise, a student has a name and a total quiz score. Supply an appropriate constructor and methods getName(), addQuiz(score), getTotalScore(), and getAverageScore(). To compute the latter, you also need to store the number of quizzes that the student took.

- **P9.8** Modify the student class of Exercise P9.7 to compute grade point averages. Methods are needed to add a grade and get the current GPA. Specify grades as elements of a class Grade. Supply a constructor that constructs a grade from a string, such as "B+". You will also need a method that translates grades into their numeric values (for example, "B+" becomes 3.3).

- **P9.9** Implement a class ComboLock that works like the combination lock in a gym locker, as shown here. The lock is constructed with a combination—three numbers between 0 and 39. The reset method resets the dial so that it points to 0. The turnLeft and turnRight methods turn the dial by a given number of ticks to the left or right. The open method attempts to open the lock. The lock opens if the user first turned it right to the first number in the combination, then left to the second, and then right to the third.

![](img/750b92790cdabe8df976962ba8bc905d_521_1.png)

```
class ComboLock:
    def __init__(self, secret1, secret2, secret3):
```
