
- 12. What's wrong with the following class declarations?

```
class BaseClass
{
public:
	virtual void BaseAlpha();
private:
	float baseField;
};
```

```
class DerivedClass : public BaseClass
{
public:
	virtual void BaseAlpha();
private:
	int derivedField;
};
```

- 13. Explain the difference between an is-a relationship and a has-a relationship.

- 14. When we code a derived class in separate files, which of the following steps do we take?

  - a. Include the base class specification and implementation file in both the derived class specification file and its implementation files.
  - b. Include the base class specification file in the derived class specification file, and include the base class implementation file in the derived class implementation file.
  - c. Include the base class specification file in the derived class specification file.
  - d. Include the base class implementation file in the derived class implementation file.

- 15. What is the task of the brainstorming phase?

- 16. What is the task of the filtering phase?

- 17. What is the task of the scenario exploration phase?

- 18. What is the task of the responsibility algorithm phase?

- 19. At which phase is a concrete data representation chosen?

## Programming Warm-Up Exercises

- 1. Given the following declaration for a TestScore class, write a derived class declaration called IDScore that adds an integer student ID number as a private member, and that supplies (1) a constructor whose parameters correspond to the three member fields, and (2) an observer that returns the ID number.

```
class TestScore
{
public:
	TestScore(string name, int score);
	string GetName() const;
	int GetScore() const;
private:
	string studentName;
	int studentScore;
};
```

- 2. Write the implementation file for the TestScore class in Exercise 1. The constructor just assigns its parameters to the private data members, and the observers simply return the corresponding member.

- 3. Write the implementation file for the IDScore class in Exercise 1. The constructor just assigns its parameters to the private data members, and the observer simply returns the corresponding member.

- 4. Write the specification file for a class called Exam that uses composition to create an array of 100 objects of class IDScore as defined in Exercise 1. The class can use the default constructor, and it will have a function that assigns an IDScore object to a location in the array, given the object and the location as parameters. The class should also have an observer that returns the IDScore object at the position specified by its parameter.

- 5. Write the implementation file for class Exam as defined in Exercise 4.

- 6. The following class represents a telephone number in the United States:

```
// SPECIFICATION FILE (phone.h)
enum PhoneType {HOME, OFFICE, CELL, FAX, PAGE};

class Phone
{
public:
    Phone(int newAreaCode, int newNumber, PhoneType newType);
    void write() const;

private:
    int areaCode;
    int number;
    PhoneType type;
};
```

Using inheritance, we want to derive an international phone number class, InternPhone, from the Phone class. For this exercise, we assume that the only change necessary is to add a country code (an integer) that identifies the country or region. The public operations of InternPhone are Write, which reimplements the Write function from the base class, and a class constructor, which takes four parameters corresponding to the four member fields in the class. Write the class declaration for the InternPhone class.

- 7. Implement the InternPhone class constructor as described in Exercise 6.

- 8. Implement the write function of the InternPhone class as described in Exercise 6.

- 9. Write a global function WritePhone that takes a single parameter and uses dynamic binding to print either a U.S. phone number (Phone class) or an international phone number (InternPhone class). Make the necessary change(s) in the declaration of the Phone class from Exercise 6 so that WritePhone executes correctly.

- 10. Given the following declaration for a class that represents a computer's inventory, write a derived class declaration (for a class called InstallRecord) that adds (1) a string field representing the location of the computer and (2) a field of class SimpleDate that holds the installation date. The new class should provide observers for each of the new fields. It should also reimplement the Write function.

```
class Computer
{
public:
    Computer(string newName, string newBrand, string newModel,
             int newSpeed, string newSerial, int newNumber);
    string GetName() const;
    string GetBrand() const;
    string GetModel() const;
    int GetSpeed() const;
    string GetSerial() const;
    int GetNumber() const;
    void Write() const;

private:
    string name;
    string brand;
    string model;
    int speed;
    string serialNumber;
    int inventoryNumber;
};
```

- 11. Implement the constructor for the `Computer` class declared in Exercise 10.

- 12. Implement the constructor for the `InstallRecord` class declared in Exercise 10.

- 13. Implement the `Write` function for the `Computer` class declared in Exercise 10. It should output each member field on a separate line.

- 14. Implement the `Write` function for the `InstallRecord` class declared in Exercise 10. It should output each member field on a separate line. Assume that the `SimpleDate` class provides a `void` function called `Write()` that outputs the date in a standard format.

## Programming Problems

- 1. Use object-oriented programming to develop an application for the game of memory. Memory consists of a 20 x 20 grid of face down cards where there is at most one pair of each card in the grid. The types of cards that are available in this version of the game are DOG, CAT, RAT, MOUSE, PENCIL, CRAYON, ROCK, BOOK, BAG, and KEY. Adding a new type of card to the game should only require the creation of a new class that inherits properties from an existing `Card` class. Each card has a unique description associated with it that will give the player something to remember that card by. Game play proceeds by flipping two cards over to determine if a matching pair has been found. After the pair has been chosen, the application should report the description of the card and if a match was found or not found. If a matching pair has been found, those cards are no longer able to be chosen and the application should report if a card is chosen that already corresponds to a match and will allow the player to choose a different card. The game continues until all matches have been found or the user types the command 'quit'.

- 2. Use object-oriented programming to develop a game application that simulates a roulette table. The roulette table has 36 numbers (1 to 36) that are arranged in three columns of 12 rows. The first row has the numbers 1 through 3, the second row contains 4 through 6, and so on. There is also a number 0 that is outside the table of numbers. The numbers in the table are colored red and black (0 is green). The red numbers are 1, 3, 5, 7, 9, 12, 14, 16, 18, 19, 21, 23, 25, 27, 30, 32, 34, and 36. The other half of the numbers are black. In a simplified set of rules, players can bet on an individual number (including 0), the red numbers, the black numbers, the even numbers, the odd numbers, the numbers 1 to 18, the numbers 19 to 36, and any of the columns or rows in the table. The user should be allowed to enter one of the bets, and the application uses the rand function from <cstdlib> as the basis for computing the number that would be rolled on the wheel. It then compares this number to the bet, and reports whether it won or lost. The process repeats until the user enters a quit command.

- 3. Use object-oriented programming to develop an extension to the application of Problem 2. The new application should allow the user to enter an initial amount of money into an account. In addition to placing a bet, the user specifies an amount to go with the bet. This amount is deducted from the account; any winnings are added to the account. The current winnings or losses (difference from the original amount) should be displayed in addition to the value of the account. Winnings are computed as follows:

  - Single-number bets pay 36 times the amount placed
  - Row bets pay 12 times the amount placed
  - Column bets pay 3 times the amount placed
  - Odd/even, red/black, and high/low half-bets pay 2 times the amount placed
  - The user should not be allowed to bet more than the amount in the account.

- 4. Use object-oriented programming to develop a game application that plays the children's game of rock, paper, scissors. The user enters a letter, indicating his or her choice. When a choice is entered, the rand function from <cstdlib> is used to pick a value in the range of 1 through 3, with 1 corresponding to rock, 2 corresponding to paper, and 3 corresponding to scissors. The computer's choice is compared to the user's choice according to these rules: rock breaks scissors, scissors cut paper, paper covers rock. Choices that match are considered ties. Output a count of the wins by the user and the computer, and of the ties. The application ends when the user enters an invalid choice.

- 5. Use object-oriented programming to develop an extension to the application of Problem 4. The new application should accept either the original single letter or the full words (rock, paper, scissors). The capitalization of the words should not matter. The extended application should end only when the user enters "a" or "quit" as a choice and should prompt the user for one of the valid choices if an invalid value is entered.

- 6. Use the Computer and InstallRecord classes declared in Programming Warm-Up Exercises 10 to 14, together with the SortedList class developed in Chapter 13, as the basis for an object-oriented program that keeps track of a company's computer inventory. The company has at most 500 computers. The following operations should be supported:

  - Add a new computer to the list.
  - Delete a computer from the list.
  - Change the location of a computer.
  - Print a list of all computers in inventory-number order.
  - Print a list of all computers in a given location.
  - Print a list of all computers of a particular brand.
  - Print a list of all computers installed before a given date.

  The application should keep the list sorted by inventory number. It should read an initial list from a file called original.dat. At the end of processing, it should write the current data in the list onto a file called update.dat in a format that could be read back in by the program as an initial list. You will also need to develop the SimpleDate class to the degree necessary to support the application.
