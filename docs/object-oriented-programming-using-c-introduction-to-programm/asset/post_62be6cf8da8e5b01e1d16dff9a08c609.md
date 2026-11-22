
functions; in other words, make sure some are close to the end of a month. Loop to call the increaseDay() function five times for each Date, displaying each version of the Date as soon as it is increased. Write a main() function that instantiates several objects of the Date class and tests the member functions. Save the file as Date3.cpp.

- d. Add instructions to the increaseDay() function so that when the month becomes more than 12, the year increases by 1, and the month and day are set to 1. Write a main() function that declares a Date object. Set the Date to 12/29/2007 and call the increaseDay() function 400 times, displaying each version of the Date as soon as it is increased. Examine the output to make sure each month and year changes correctly. Save the file as Date4.cpp.

- 9. a. Define a class named CoffeeOrder. Declare a private static field that holds the price of a cup of coffee as $1.25. Include private integer fields that you set to a flag value of 1 or 0 to indicate whether the order should have any of the following: cream, milk, sugar, or artificial sweetener. Include a public function that takes a user's order from the keyboard and sets the values of the four fields in response to four prompts. If the user indicates both milk and cream, turn off the milk flag to allow only cream. If the user indicates both sugar and artificial sweetener, turn off the artificial sweetener flag, allowing only sugar. Include another function that displays the user's completed order. Write a main() function that declares a CoffeeOrder object and calls the data entry and display methods. Save the file as Coffee.cpp.

- b. Using the CoffeeOrder class, write a main() function that continues to ask a user for an order in a loop until the user indicates the order is complete or 10 orders have been placed, whichever comes first. After the user indicates that ordering is complete, display a recap of all the coffee orders, including the cream, milk, sugar, and sweetener status of each, as well as a count of the number of coffees ordered and the total price. Save the file as Coffee2.cpp.

- 10. a. Define a class named TaxReturn that contains a tax ID number, last name, first name, annual income, number of dependents, and amount of tax owed for a taxpayer. Include constant static fields that hold the tax rates for the situations shown in the following table.

| Income ($) | 0 dependents | 1 dependent | 2 or more dependents |
|---|---|---|---|
| 0–10,000 | 0.10 | 0.08 | 0.07 |
| 10,001–30,000 | 0.12 | 0.11 | 0.09 |
| 30,001–60,000 | 0.18 | 0.15 | 0.13 |
| 60,001 and up | 0.25 | 0.22 | 0.19 |

Include a static function that displays the tax table. Write a main() function that contains a single statement that displays the tax table. Save the file as TaxReturn.cpp.

- b. Add two public functions to the TaxReturn class: setAll(), which can set the field values and display(), which can display them. The setAll() function accepts arguments for the tax ID number, last and first names, annual income, and number of dependents. The setAll() function should then call a private function that computes the tax owed. Create an array of 10 TaxReturn objects. In a loop, prompt the user for ID number, first and last name, annual income, and number of dependents, then use these values to set a TaxReturn's fields. At the end of the loop, display all the values for all 10 TaxReturn objects, including the tax owed. Save the file as TaxReturn2.cpp.

11. Each of the following files in the Chapter07 folder of the data files provided with your book contains syntax and/or logical errors. Determine the problem in each case and fix the program. Save your solutions by adding “Fixed” to the file name, as in DEBUG7-1Fixed.cpp.

- a. DEBUG7-1.cpp
- b. DEBUG7-2.cpp
- c. DEBUG7-3.cpp
- d. DEBUG7-4.cpp

## CASE PROJECT 1

In previous chapters, you have been developing a Fraction structure for Teacher’s Pet Software. Now you will develop a class that contains the fields and functions that a Fraction needs. Create a Fraction class with three private data fields for whole number, numerator, and denominator. Also create a constant static public field to hold the symbol that separates a numerator and denominator when a Fraction is displayed—the slash. Create three public member functions for the class, as follows:

- An enterFraction() function that prompts the user to enter values for the Fraction. Do not allow the user to enter a value of 0 for the denominator of any Fraction; continue to prompt the user for a denominator value until a valid one is entered.

- A reduceFraction() function that reduces a Fraction to proper form. For example, a Fraction with the value 0 2/6 would be reduced to 0 1/3 and a Fraction with the value 4 18/4 would be reduced to 8 1/2.

- A displayFraction() function that displays the Fraction whole number, numerator, slash, and denominator.

Add any other functions to the Fraction class that will be useful to you. Create a main() function that declares a Fraction object, and continues to get Fraction values from the user until the user enters a Fraction with value 0 (both the whole number and numerator are 0). For each Fraction entered, display the Fraction, reduce the Fraction, and display the Fraction again.

## CASE PROJECT 2

In previous chapters, you have been developing a BankAccount structure for Parkville Bank. Now you will develop a class that contains the fields and functions that a BankAccount needs. Create a class containing private fields that hold the account number and the account balance. Include a constant static field that holds the annual interest rate (3 percent) earned on accounts at Parkville Bank. Create three public member functions for the class, as follows:

- An enterAccountData() function that prompts the user for values for the account number and balance. Allow neither a negative account number nor one less than 1000, and do not allow a negative balance; continue to prompt the user until valid values are entered.

- A computeInterest() function that accepts an integer argument that represents the number of years the account will earn interest. The function displays the account number, then displays the ending balance of the account each year, based on the interest rate attached to the BankAccount.

- A displayAccount() function that displays the details of the BankAccount.

Create a main() function that declares an array of 10 BankAccount objects. After the first BankAccount object is entered, ask the user if he or she wants to continue. Prompt the user for BankAccount values until the user wants to quit or enters 10 BankAccount objects, whichever comes first. For each BankAccount entered, display the BankAccount details. Then prompt the user for a term with a value between 1 and 40 inclusive. Continue to prompt the user until a valid value is entered. Then pass the array of BankAccount objects, the count of valid objects in the array, and the desired term to a function that calculates and displays the values of each of the BankAccounts after the given number of years at the standard interest rate.

## UP FOR DISCUSSION

- 1. In this chapter, you learned that instance data and methods belong to objects (which are class members), but that static data and methods belong to a class as a whole. Consider the real-life class named StateInTheUnitedStates. Name some real-life attributes of this class that are static attributes and instance attributes. Create another example of a real-life class and discuss what its static and instance members might be.

- 2. Think of some practice or position to which you are opposed. For example, you might have objections to organizations on the far right or left politically. Now suppose that such an organization offered you twice your annual salary to create Web sites for them. Would you do it? Is there a price at which you would do it? What if the organization was not so extreme, but featured products you found distasteful? What if the Web site you designed was not objectionable, but the parent company’s policies were objectionable? For example, if you are opposed to smoking, would you design a Web site for a tobacco company? At what price? What if the site just displayed sports scores without promoting smoking directly?
