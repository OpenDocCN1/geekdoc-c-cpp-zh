
- 27. Consider the following definition of the class myClass: (11)

```
class myClass
{
public:
    void setX(int a);
    //Function to set the value of x.
    //Postcondition: x = a;
    void printX() const;
    //Function to output x.
    static void printCount();
    //Function to output count.
    static void incrementCount();
    //Function to increment count.
    //Postcondition: count++;
    myClass(int a = 0);
    //constructor with default parameters
    //Postcondition: x = a;
    //If no value is specified for a, x = 0;

private:
    int x;
    static int count;
};
```

- a. Write a C++ statement that initializes the member variable count to 0.
- b. Write a C++ statement that increments the value of count by 1.
- c. Write a C++ statement that outputs the value of count.
- d. Write the definitions of the functions of the class myClass as described in its definition.
- e. Write a C++ statement that declares myObject1 to be a myClass object and initializes its member variable x to 5.
- f. Write a C++ statement that declares myObject2 to be a myClass object and initializes its member variable x to 7.
- g. Which of the following statements are valid? (Assume that myObject1 and myObject2 are as declared in Parts e and f)

```
myObject1.printCount();    //line 1
myObject1.printX();        //line 2
myClass.printCount();      //line 3
myClass.printX();          //line 4
myClass::count++;          //line 5
```

- h. Assume that myObject1 and myObject2 are as declared in Parts e and f. What is the output of the following C++ code?

```
myObject1.printX();
cout << endl;
myObject.incrementCount();
myClass::incrementCount();

myObject1.printCount();
cout << endl;
myObject2.printCount();
cout << endl;
myObjectX.printX();
cout << endl;
myObject.setX(14);
myObject1.incrementCount();
myObject1.printX();
cout << endl;
myObject.printCount();
cout << endl;
myObject.printCount();
cout << endl;
```

- 28. In Example 10-9, we designed the class die. Using this class, declare an array named rolls of 100 components of type die. Write C++ statements to roll each die of the array rolls, find and output the highest number rolled and the number of times this number was rolled, and find and output the number that is rolled the maximum number of times together with its count. Also write a program to test your statements. (1, 3)

## PROGRAMMING EXERCISES

- 1. Chapter 9 defined the struct studentType to implement the basic properties of a student. Define the class studentType with the same components as the struct studentType, and add member functions to manipulate the data members. (Note that the data members of the class studentType must be private.) Write a program to illustrate how to use the class studentType.

- 2. Write a program that uses the class houseType defined in Exercises 11 and 12.

- 3. Write a program to illustrate how to use the class temporary, designed in Exercises 13 and 14 of this chapter. Your program should not use the statements given in Exercises 15 and 16. Also, your program must contain statements that would ask the user to enter data of an object and use the member function set to initialize the object.

- 4. Write a program that converts a number entered in Roman numerals to a positive integer. Your program should consist of a class, say, romanType. An object of type romanType should do the following:
  - a. Store the number as a Roman numeral.
  - b. Convert and store the number as a positive integer.
  - c. Print the number as a Roman numeral or positive integer as requested by the user.

The integer values of the Roman numerals are:

| M | 1000 |
| D | 500 |
| C | 100 |
| L | 50 |
| X | 10 |
| V | 5 |
| I | 1 |

  - d. Test your program using the following Roman numerals: MCXIV, CCCLIX, MDCLXVI.

- 5. Design and implement a class dayType that implements the day of the week in a program. The class dayType should store the day, such as Sun for Sunday. The program should be able to perform the following operations on an object of type dayType:
  - a. Set the day.
  - b. Print the day.
  - c. Return the day.
  - d. Return the next day.
  - e. Return the previous day.
  - f. Calculate and return the day by adding certain days to the current day. For example, if the current day is Monday and we add 4 days, the day to be returned is Friday. Similarly, if today is Tuesday and we add 13 days, the day to be returned is Monday.
  - g. Add the appropriate constructors.

- 6. Write the definitions of the functions to implement the operations for the class dayType as defined in Programming Exercise 5. Also, write a program to test various operations on this class.

- 7. This chapter defines the class clockType to implement time in a program. Add functions to this class so that a program that uses this class can set only the hours, minutes, or seconds and retrieve only the hours, minutes, or seconds. Also write a program to test your class.

- 8. Enhance Programming Exercise 7 by adding functions to the class clockType so that a program that uses this class can perform the following operations:
  - a. Returns the elapsed time of the day of a clock in seconds.
  - b. Returns the remaining time of the day of a clock in seconds.
  - c. Determine and output how far apart in time two clocks are? Output the time in the form hr:min:sec.

  Also write a program to test your class.

- 9. Example 10-10 defined a class personType to store the name of a person. The member functions that we included merely print the name and set the name of a person. Redefine the class personType so that, in addition to what the existing class does, you can:
  - a. Set the first name only.
  - b. Set the last name only.
  - c. Store and set the middle name.
  - d. Check whether a given first name is the same as the first name of this person.
  - e. Check whether a given last name is the same as the last name of this person.

  Write the definitions of the member functions to implement the operations for this class. Also, write a program to test various operations on this class.

- 10. a. Some of the characteristics of a book are the title, author(s), publisher, ISBN, price, and year of publication. Design a class bookType that defines the book as an ADT.
  - i. Each object of the class bookType can hold the following information about a book: title, up to four authors, publisher, ISBN, price, and number of copies in stock. To keep track of the number of authors, add another member variable.
  - ii. Include the member functions to perform the various operations on objects of type bookType. For example, the usual operations that can be performed on the title are to show the title, set the title, and check whether a title is the same as the actual title of the book. Similarly, the typical operations that can be performed on the number of copies in stock are to show the number of copies in stock, set the number of copies in stock, update the number of copies in stock, and return the number of copies in stock. Add similar operations for the publisher, ISBN, book price, and authors. Add the appropriate constructors and a destructor (if one is needed).
  - b. Write the definitions of the member functions of the class bookType.
  - c. Write a program that uses the class bookType and tests various operations on the objects of the class bookType. Declare an array of 100 components of type bookType. Some of the operations that you should perform are to search for a book by its title, search by ISBN, and update the number of copies of a book.

- 11. In this exercise, you will design a class memberType.
  - a. Each object of memberType can hold the name of a person, member ID, number of books bought, and amount spent.
  - b. Include the member functions to perform the various operations on the objects of memberType—for example, modify, set, and show a person’s name. Similarly, update, modify, and show the number of books bought and the amount spent.
  - c. Add the appropriate constructors.
  - d. Write the definitions of the member functions of memberType.
  - e. Write a program to test various operations of your class memberType.

- 12. Using the classes designed in Programming Exercises 10 and 11, write a program to simulate a bookstore. The bookstore has two types of customers: those who are members of the bookstore and those who buy books from the bookstore only occasionally. Each member has to pay a $10 yearly membership fee and receives a 5% discount on each book purchased.

  For each member, the bookstore keeps track of the number of books purchased and the total amount spent. For every eleventh book that a member buys, the bookstore takes the average of the total amount of the last 10 books purchased, applies this amount as a discount, and then resets the total amount spent to 0.

  Write a program that can process up to 1000 book titles and 500 members. Your program should contain a menu that gives the user different choices to effectively run the program; in other words, your program should be user driven.

- 13. The method sellProduct of the Juice Machine programming example gives the user only two chances to enter enough money to buy the product. Rewrite the definition of the method sellProduct so that it keeps prompting the user to enter more money as long as the user has not entered enough money to buy the product. Also, write a program to test the method.

- 14. Write the definition of a class, swimmingPool, to implement the properties of a swimming pool. Your class should have the instance variables to store the length (in feet), width (in feet), depth (in feet), the rate (in gallons per minute) at which the water is filling the pool, and the rate (in gallons per minute) at which the water is draining from the pool. Add appropriate constructors to initialize the instance variables. Also add member functions to do the following: determine the amount of water needed to fill an empty or partially filled pool, determine the time needed to completely or partially fill or empty the pool, and add or drain water for a specific amount of time.

- 15. (Tic-Tac-Toe) Write a program that allows two players to play the tic-tac-toe game. Your program must contain the class ticTacToe to implement a ticTacToe object. Include 3-by-3 two-dimensional array, as a private member variable, to create the board. If needed, include additional member variables. Some of the operations on a ticTacToe object are printing the current board, getting a move, checking if a move is valid, and determining the winner after each move. Add additional operations as needed.
