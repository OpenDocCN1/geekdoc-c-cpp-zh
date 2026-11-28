
2010 Rain Report for Neversnows County

Total rainfall: 23.19 inches
Average monthly rainfall: 1.93 inches
The least rain fell in January with 0.24 inches.
The most rain fell in April with 4.29 inches.

## 8. Chips and Salsa Version 2

Revise Programming Challenge 3 to use an array of Product objects instead of two parallel arrays. The Product class will need member variables to hold a product name and a quantity.

## 9. Stats Class and Rainfall Statistics

Create a Stats class whose member data includes an array capable of storing 30 double data values, and whose member functions include total, average, lowest, and highest functions for returning information about the data to the client program. These are general versions of the same functions you created for Programming Challenge 7, but now they belong to the Stats class, not the application program. In addition to these functions, the Stats class should have a Boolean storeValue function that accepts a double value from the client program and stores it in the array. It is the job of this function to keep track of how many values are currently in the array, so it will know where to put the next value it receives and will know how many values there are to process when it is carrying out its other functions. It is also the job of this function to make sure that no more than 30 values are accepted. If the storeValue function is able to successfully store the value sent to it, it should return true to the client program. However, if the client program tries to store a thirty-first value, the function should not store the value and should return false to the client program.

The client program should create and use a Stats object to carry out the same rainfall analysis requested by Programming Challenge 7. Notice that the Stats object does no I/O. All input and output is done by the client program.

## 10. Stats Class and Track Statistics

Write a client program that uses the Stats class you created for Programming Challenge 9 to store and analyze “best” 100-yard dash times for each of the 15 runners on a track team. As in Programming Challenge 8, all I/O is done by the client program. In addition to main, the client program should have two other functions: a getData function to accept input from the user and send it to the Stats object and a createReport function that creates and displays a report similar to the one shown here.

### Tulsa Tigers Track Team

Average 100 yard-dash time: 11.16 seconds
Slowest runner: Jack 13.09 seconds
Fastest runner: Will 10.82 seconds

## 11. Character Converter Class

Create a CharConverter class that performs various operations on strings. It should have the following two public member functions to start with. Your instructor may ask you to add additional functions to the class.

- The uppercase member function accepts a string and returns a copy of it with all lowercase letters converted to uppercase. If a character is already uppercase, or is not a letter, it should be left alone.

- The properWords member function accepts a string of words separated by spaces and returns a copy of it with the first letter of each word converted to uppercase.

Write a simple program that uses the class. It should prompt the user to input a string. Then it should call the properWords function and display the resulting string. Finally, it should call the uppercase function and display this resulting string. The program should loop to allow additional strings to be converted and displayed until the user chooses to quit.

## 12. Driver's License Exam

The State Department of Motor Vehicles (DMV) has asked you to write a program that grades the written portion of the driver's license exam, which has 20 multiple choice questions. Here are the correct answers:

| 1.B | 5.C | 9.C | 13.D | 17.C |
| --- | --- | --- | --- | --- |
| 2.D | 6.A | 10.D | 14.A | 18.B |
| 3.A | 7.B | 11.B | 15.D | 19.D |
| 4.A | 8.A | 12.C | 16.C | 20.A |

To do this you should create a testGrader class. The class will have an answers array of 20 characters, which holds the correct test answers. It will have two public member functions that enable user programs to interact with the class: setKey and grade. The setKey function receives a 20-character string holding the correct answers and copies this information into its answers array. The grade function receives a 20-character array holding the test taker's answers and compares each of their answers to the correct one. An applicant must correctly answer 15 or more of the 20 questions to pass the exam. After “grading” the exam, the grade function should create and return to the user a string that includes the following information:

- a message indicating whether the applicant passed or failed the exam
- the number of right answers and the number of wrong answers
- a list of the question numbers for all incorrectly answered questions.

The client program that creates and uses a testGrader object should first make a single call to setKey, passing it a string containing the 20 correct answers. Once this is done it should allow a test taker's 20 answers to be entered, making sure only answers of A–D are accepted, and store them in a 20-character array. Then it should call the grade function to grade the exam and should display the string the function returns. The program should loop to allow additional tests to be entered and graded until the user indicates a desire to quit.

## 13. Array of Payroll Objects

Design a Payroll class that has data members for an employee's hourly pay rate and number of hours worked. Write a program with an array of seven Payroll objects. The program should read the number of hours each employee worked and their hourly pay rate from a file and call class functions to store this information in the appropriate objects. It should then call a class function, once for each object, to return the employee's gross pay, so this information can be displayed. Sample data to test this program can be found in the payroll.dat file.

## 14. Drink Machine Simulator

Create a class that simulates and manages a soft drink machine. Information on each drink type should be stored in a structure that has data members to hold the drink name, the drink price, and the number of drinks of that type currently in the machine.

The class should have an array of five of these structures, initialized with the following data.

| Drink Name | Cost | Number in Machine |
|---|---|---|
| Cola | 1.00 | 20 |
| Root beer | 1.00 | 20 |
| Orange soda | 1.00 | 20 |
| Grape soda | 1.00 | 20 |
| Bottled water | 1.50 | 20 |

The class should have two public member functions, displayChoices (which displays a menu of drink names and prices) and buyDrink (which handles a sale). The class should also have at least two private member functions, inputMoney, which is called by buyDrink to accept, validate, and return (to buyDrink) the amount of money input, and dailyReport, which is called by the destructor to report how many of each drink type remain in the machine at the end of the day and how much money was collected. You may want to use additional functions to make the program more modular.

The client program that uses the class should have a main processing loop which calls the displayChoices class member function and allows the patron to either pick a drink or quit the program. If the patron selects a drink, the buyDrink class member function is called to handle the actual sale. This function should be passed the patron's drink choice. Here is what the buyDrink function should do:

- Call the inputMoney function, passing it the patron's drink choice.
- If the patron no longer wishes to make the purchase, return all input money.
- If the machine is out of the requested soda, display an appropriate "sold out" message and return all input money.
- If the machine has the soda and enough money was entered, complete the sale by updating the quantity on hand and money collected information, calculating any change due to returned to the patron, and delivering the soda. This last action can be simulated by printing an appropriate "here is your beverage" message.

Input Validation: Only accept valid menu choices. Do not deliver a beverage if the money inserted is less than the price of the selected drink.
