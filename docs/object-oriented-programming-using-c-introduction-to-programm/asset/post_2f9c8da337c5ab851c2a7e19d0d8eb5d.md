
Coupling is either **tight coupling** or **loose coupling**, depending on how much one function depends on information from another.

**Cohesion** refers to how well the operations in a function relate to one another. In highly cohesive functions, all operations are related.

**Functional cohesion** occurs when all of the function operations contribute to the performance of only one task.

## REVIEW QUESTIONS

- 1. Which of the following is not a classification of class member functions?
  - a. inspector functions
  - b. detective functions
  - c. mutator functions
  - d. auxiliary function

- 2. A ______ is called automatically each time an object is created.
  - a. compiler
  - b. builder
  - c. constructor
  - d. destructor

- 3. Which of the following is equivalent to `double money = 4.56;`?
  - a. `double 4.56 = money;`
  - b. `money double = 4.56;`
  - c. `double money(4.56);`
  - d. `float money = 4.56;`

- 4. A class named `Carpet` contains three data fields, `int length`, `int width`, and `double price`. A program declares `Carpet myRug(129.95);`. You know that ______.
  - a. the length is 129.95
  - b. the width is 129.95
  - c. the price is 129.95
  - d. You do not know any of the above.

- 5. The most common use of constructors is to ______.
  - a. initialize data fields
  - b. perform mathematical calculations
  - c. call mutator functions
  - d. deallocate memory

- 6. Which of the following is a legal constructor definition for a class named Table?
  - a. Table ();
  - b. void Table ();
  - c. TableConstructor ();
  - d. All of the above are legal constructor definitions.

- 7. A constructor that requires no arguments is an example of a __________ constructor.
  - a. no fault
  - b. default
  - c. faultless
  - d. static

- 8. A constructor is defined as LightBulb(int = 60). The parameter is assigned to a field named watts. When you define an object as LightBulb oneBulb (90), the watts variable will be set to ______.
  - a. 0
  - b. 60
  - c. 90
  - d. 150

- 9. A constructor is defined as Computer (int = 512, int = 2, double = 1000.00). Which of the following is a legal statement that uses the constructor?
  - a. Computer myMachine (128);
  - b. Computer myMachine (1234.56);
  - c. Computer myMachine (256, 899.99);
  - d. All of the above are legal.

- 10. When you want to override one of four constructor default values for an object you are instantiating, you also must ______.
  - a. override all parameters to the right of the one you want to override
  - b. override all parameters to the left of the one you want to override
  - c. override all parameters in the constructor
  - d. not override any other parameters in the constructor

- 11. A constructor has been defined as Painting(string = "oil", int = 0). The first argument is used to set the Painting's medium and the second sets the price. Which of the following can you use to declare an oil Painting valued at $20000?
  - a. Painting myArtWork (2000);
  - b. Painting myArtWork ("oil", 2000);
  - c. Painting myArtWork ;
  - d. Two of the above

- 12. A constructor has been defined as Painting(string = "oil", int = 0 ). Which of the following can you use to declare an oil Painting valued at $0?
  - a. Painting myArtWork;
  - b. Painting myArtWork();
  - c. Painting myArtWork(0, "oil");
  - d. Two of the above

- 13. Whenever a class contains two constructors, the constructors are ______.
  - a. default constructors
  - b. destructors
  - c. overloaded
  - d. static

- 14. A constructor has been defined as FlowerSeed(int = 7 ). Which of the following constructors could coexist with the defined constructor without any possible ambiguity?
  - a. FlowerSeed(int);
  - b. FlowerSeed();
  - c. FlowerSeed(int = 10, int = 18);
  - d. FlowerSeed(int, double);

- 15. When an object goes out of scope, a(n) ______ is called automatically.
  - a. destructor
  - b. constructor
  - c. overloaded function
  - d. operating system error message

- 16. Which is a legal destructor for the Game class?
  - a. Game();
  - b. ~Game();
  - c. void ~Game();
  - d. Two of the above are legal destructors for the Game class.

- 17. The primary reason you want to use #define, #ifdef, and #endif is to
  - a. provide names for class constructors and destructors
  - b. save memory
  - c. avoid declaring a class twice
  - d. ensure a class has been declared before using it

- 18. A function must calculate federal withholding tax for each employee's paycheck. According to the general guidelines mentioned in this chapter, the best function name is _______.
  - a. fwt ( ) for federal withholding tax, because it is short, saving typing
  - b. governmentTakesTooMuch ( ) because it makes a political statement and amuses your co-workers
  - c. calculatefederalwithholdingforeachemployee ( ) because it is very descriptive
  - d. calculateWithholdingTax ( ) because it is descriptive and capitalizes each new word

- 19. The measure of the strength of the connection between two functions is called _______.
  - a. coupling
  - b. cohesion
  - c. pathological
  - d. blending

- 20. The best functions have _______.
  - a. low cohesion and loose coupling
  - b. low cohesion and tight coupling
  - c. high cohesion and loose coupling
  - d. high cohesion and tight coupling

## EXERCISES

- 1. Perform the following tasks:
  - a. Create a class named TestClass that holds a single private integer field and a public constructor. The only statement in the constructor is one that displays the message “Constructing”. Write a main ( ) function that instantiates one object of the TestClass. Save the file as TestClass.cpp in the Chapter08 folder. Run the program and observe the results.
  - b. Write another main ( ) function that instantiates an array of 10 TestClass objects. Save the file as TestClassArray.cpp. Run this program and observe the results.

- 2. Write the class definition for a Date class that contains three integer data members: month, day, and year. Include a default constructor that assigns the date 1/1/2000 to any new object that does not receive arguments. Also include a function that displays the Date object. Write a main ( ) function in which you instantiate two Date objects—one that you create using the default constructor values, and one that you create using three arguments—and display its values. Save the file as Date.cpp. You will use the Date class in other exercises in this chapter.

- 3. Create a Person class that includes fields for last name, first name, and zip code. Include a default constructor that initializes last name, first name, and zip code to “X” if no arguments are supplied. Also include a display function. Write a main( ) function that instantiates and displays two Person objects: one that uses the default values, and one for which you supply your own values. Save the file as Person.cpp. You will use the Person class in other exercises in this chapter.

- 4. Create a class named Time that contains integer fields for hours and minutes. Store the hours in military time, that is, 0 through 23. Add a function that displays the fields, using a colon to separate hours and minutes. (Make sure the minutes display as two digits. For example, 3 o'clock should display as 3:00, not 3:0.) Add another function that takes an argument that represents minutes to add to the time. The function updates the time based on the number of minutes added. For example, 12:30 plus 15 is 12:45; 14:50 plus 20 is 15:10; and 23:59 plus 2 is 0:01. The Time constructor requires an argument for hours. The argument for minutes is optional; the value defaults to 0 if no argument is supplied. The constructor ensures that the hours field is not greater than 23 and that the minutes field is not greater than 59; default to these maximum values if the arguments to the constructor are out of range. Create a main( ) function that instantiates an array of at least four Time objects and demonstrates that they display correctly both before and after varying amounts of time have been added to them. Save the file as Time.cpp. You will use the Time class in another exercise in this chapter.

- 5. Create a class named SavingsAccount. Provide fields for the customer (use the Person class from Exercise 3), account number, balance, and interest rate. Provide two constructors. One requires a customer and sets each numeric field to 0; the other requires a customer and an account number and sets the account's opening balance to $100 at 3% interest. Include a function that displays an account's data fields. Write a main( ) function that instantiates one SavingsAccount object of each type and displays their values. Save the file as SavingsAccount.cpp.

- 6. Create a class named RealtorCommission. Fields include the sale price of a house, the sales commission rate, and the commission. Create two constructors. Each constructor requires the sale price (expressed as a double) and the commission rate. One constructor requires the commission rate to be a double, such as .06. The other requires the sale price and the commission rate expressed as a whole number, such as 6. Each constructor calculates the commission value based on the price of the house multiplied by the commission rate. The difference is that the constructor that accepts the whole number must convert it to a percentage by dividing by 100. Also include a display function for the fields contained in the RealtorCommission class. Write a main( ) function that instantiates at least two RealtorCommission objects—one that uses a decimal and one that uses a whole number as the commission rate. Display the RealtorCommission object values. Save the file as RealtorCommission.cpp.

- 7. Create a class named StudentGrade. Include fields for a student ID number, student name (use the Person class from Exercise 3), numeric test score, possible points, and letter grade. Create a constructor that requires the student ID, name, and test score, and
