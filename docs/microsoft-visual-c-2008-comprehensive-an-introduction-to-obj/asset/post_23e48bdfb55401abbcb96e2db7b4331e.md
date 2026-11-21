
## REVIEW QUESTIONS

- 1. The principle that you can apply your knowledge of a general category to more specific objects is _______.
  - a. polymorphism
  - b. encapsulation
  - c. inheritance
  - d. structure

- 2. Which of the following is _not_ a benefit of using inheritance when creating a new class?
  - a. You save time, because you need not create fields and methods that already exist in a parent class.
  - b. You reduce the chance of errors, because the parent class methods have already been used and tested.
  - c. You make it easier for anyone who has used the parent class to understand the new class because the programmer can concentrate on the new features.
  - d. You save computer memory because when you create objects of the new class, storage is not required for parent class fields.

- 3. A child class is also called a(n) _______.
  - a. extended class
  - b. base class
  - c. superclass
  - d. delineated class

- 4. Assuming that the following classes are well named, which of the following is a parent class of _House_?
  - a. _Apartment_
  - b. _Building_
  - c. _Victorian_
  - d. _myHouse_

- 5. A derived class usually contains _______ than its parent.
  - a. more fields and methods
  - b. the same number of fields but fewer methods
  - c. fewer fields but more methods
  - d. fewer fields and methods

- 6. When you create a class that is an extension or child of another class, you use a(n) _______ between the derived class name and its base class name.
  - a. ampersand
  - b. colon
  - c. dot
  - d. hyphen

- 7. A base class named _Garden_ contains a private field _width_ and a property _public int Width_ that contains _get_ and _set_ accessors. A child class named _VegetableGarden_ does not contain a `Width` property. When you write a class in which you declare an object as follows, what statement can you use to access the `VegetableGarden`'s width?
`VegetableGarden myGarden = new VegetableGarden();`
  - a. myGarden.Width
  - b. myGarden.base.Width
  - c. VegetableGarden.Width
  - d. You cannot use `Width` with a `VegetableGarden` object.

- 8. When a parent class contains a `private` data field, the field is ______ the child class.
  - a. hidden in
  - b. not a member of
  - c. directly accessible in
  - d. public in

- 9. When a base class and a derived class contain a method with the same name and argument list, and you call the method using a derived class object, ______.
  - a. you receive an error message
  - b. the base class version overrides the derived class version
  - c. the derived class version overrides the base class version
  - d. both method versions execute

- 10. Which of the following is an English-language form of polymorphism?
  - a. seeing a therapist and seeing the point
  - b. moving friends with a compelling story and moving friends to a new apartment
  - c. both of these
  - d. neither of these

- 11. When base and derived classes contain a method with the same name and argument list, you can use the base class method within the derived class by using the keyword ______ before the method name.
  - a. new
  - b. override
  - c. base
  - d. super

- 12. In a program that declares a derived class object, you ______ assign it to an object of its base class type.
  - a. can
  - b. cannot
  - c. must
  - d. should not

- 13. The ultimate base class for all other class types is _______.
  - a. Base
  - b. Super
  - c. Parent
  - d. Object

- 14. All of the following are Object class methods except _______.
  - a. ToString()
  - b. Equals()
  - c. Print()
  - d. GetHashCode()

- 15. When you create any derived class object, _______.
  - a. the base class and derived class constructors execute simultaneously
  - b. the base class constructor must execute first; then the derived class constructor executes
  - c. the derived class constructor must execute first; then the base class constructor executes
  - d. neither the base class nor the derived class constructor executes

- 16. When a base class constructor requires arguments, then each derived class _______.
  - a. must include a constructor
  - b. must include a constructor that requires arguments
  - c. must include two or more constructors
  - d. must not include a constructor

- 17. When you create an abstract class, _______.
  - a. you can inherit from it
  - b. you can create concrete objects from it
  - c. both of these are true
  - d. neither of these is true

- 18. When you create an abstract method, you provide _______.
  - a. the keyword abstract
  - b. curly braces
  - c. method statements
  - d. all of these

- 19. Within an interface, _______.
  - a. no methods can be abstract
  - b. some methods might be abstract
  - c. some, but not all, methods must be abstract
  - d. all methods must be abstract

- 20. Abstract classes and interfaces are similar in that _______.
  - a. you can instantiate concrete objects from both
  - b. you cannot instantiate concrete objects from either one
  - c. all methods in both must be abstract
  - d. neither can contain nonabstract methods

## EXERCISES

- 1. Create a class named Game that contains a string with the name of the Game and an integer that holds the maximum number of players. Include properties with get and set accessors for each field. Also, include a ToString() method that overrides the Object class's ToString() method and returns a string that contains the name of the class (using GetType()), the name of the Game, and the number of players. Create a child class named GameWithTimeLimit that includes an integer time limit in minutes and a property that contains get and set accessors for the field. Write a program that instantiates an object of each class and demonstrates all the methods. Save the file as GameDemo.cs.

- 2. Create a class named Tape that includes fields for length and width in inches and properties for each field. Also include a ToString() method that returns a string constructed from the return value of the object's GetType() method and the values of the length and width fields. Derive two subclasses—VideoCassetteTape and AdhesiveTape. The VideoCassetteTape class includes an integer field to hold playing time in minutes and a property for the field. The AdhesiveTape class includes an integer field that holds a stickiness factor—a value from 1 to 10—and a property for the field. Write a program that instantiates one object of each of the three classes, and demonstrate that all of each class's methods work correctly. Be sure to use valid and invalid values when testing the numbers you can use to set the AdhesiveTape class stickiness factor. Save the file as TapeDemo.cs.

- 3.
  - a. Create a class named Order that performs order processing of a single item that sells for $19.95 each. The class has four variable fields: order number, customer name, quantity ordered, and total price. Create a constructor that requires parameters for all the fields except total price. Include public get and set accessors for each field except the total price field; that field is calculated as quantity ordered times unit price (19.95) whenever the quantity is set, so it needs only a get accessor. Also create the following for the class:
    - An Equals() method that determines two Orders are equal if they have the same order number
    - A GetHashCode() method that returns the order number
    - A ToString() method that returns a string containing all order information

    Write an application that declares a few Order objects and sets their values, making sure to create at least two with the same order number. Display the string from the ToString() method for each order. Write a method that compares two orders at a time and displays a message if they are equal. Send the Orders you created to the method two at a time and display the results. Save the file as OrderDemo.cs.

  - b. Using the Order class you created in Exercise 3a, write a new application that creates an array of five Orders. Prompt the user for values for each field. Do not allow duplicate order numbers; force the user to reenter the order when a duplicate order number is entered. When five valid orders have been entered, display them all, plus a total of all orders. Save the program as OrderDemo2.cs.

  - c. Create a ShippedOrder class that derives from Order. A ShippedOrder has a $4.00 shipping fee (no matter how many items are ordered). Override any methods in the parent class as necessary. Write a new application that creates an array of five ShippedOrders. Prompt the user for values for each, and do not allow duplicate order numbers; force the user to reenter the order when a duplicate order number is entered. When five valid orders have been entered, display them all, plus a total of all orders. Save the program as OrderDemo3.cs.

  - d. Make any necessary modifications to the ShippedOrder class so that it can be sorted by order number. Modify the OrderDemo3 application so the displayed orders have been sorted. Save the application as OrderDemo4.cs.

- 4.
  - a. Create a class named Book that includes fields for the International Standard Book Number (ISBN), title, author, and price. Include properties for each field. (An ISBN is a unique number assigned to each published book.) Create a child class named TextBook that includes a grade level and a CoffeeTableBook child class that contains no additional fields. In the child classes, override the accessor that sets a Book’s price so that TextBooks must be priced between $20.00 and $80.00, inclusive, and CoffeeTableBooks must be priced between $35.00 and $100.00, inclusive. Write a program that creates a few objects of each type and demonstrate that all of the methods and properties work correctly. Be sure to use valid and invalid values when testing the child class properties. Save the file as BookDemo.cs.

  - b. In the Book class you created in Exercise 4a, overload the Object class Equals() method to consider two Books equal if they have the same ISBN. Create a program that declares three Books; two should have the same ISBN and one should have a different one. Demonstrate that the Equals() method works correctly to compare the Books. Save the program as BookDemo2.cs.

  - c. Write an application that declares two Book objects and uses an extension method named DisplayTitleAndAuthor() with each. The method displays a Book’s title, the word “by”, and the author’s name. Save the program as BookDemo3.cs.

- 5.
  - a. Create a Patient class for the Wrightstown Hospital Billing Department. Include a patient ID number, name, age, and amount due to the hospital. Include properties and any other methods you need. Override the ToString() method to return all the details for a patient. Write an application that prompts the user for data for five
