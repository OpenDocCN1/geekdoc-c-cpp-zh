
Some of the nouns might represent objects, not classes.

We can eliminate Mercedes, Porsche, and BMW as classes because in our example, they all represent instances of cars and can be considered attributes of a car class. Also, we can eliminate the word 'car' from the list. In the description it refers to a specific car brought to the shop by a customer. Therefore, it would also represent an instance of a car class. At this point the updated list of potential classes is:

| include | Service cars | Porsche |
|---|---|---|
| delete | make+model+year+shop | sales tax |
| repair | maker | service quote |
| cars | estimate | shop |
| customer | estimated labor | telephone number |
| estimated labor charges | model | total estimated charges |
| estimated parts charges | name | year |

> NOTE: Some object-oriented designers take note of whether a noun is plural or singular. Sometimes a plural noun will indicate a class and a singular noun will indicate an object.

Some of the nouns might represent simple values that can be stored in a variable and do not require a class.

Remember, a class contains attributes and member functions. Attributes are related items, stored within an object of the class, that define the object's state. Member functions are actions of the class. A noun may be part of the name of a class. If a noun represents a type of item that would not have any identifiable attributes or member functions, then it can probably be eliminated from the list. To help determine whether a noun represents an item that would have attributes and member functions, ask the following questions about it: Would you use a group of related values to represent the item's state? Are there any obvious actions to be performed by the item?

If the answers to both of these questions are no, then the noun probably represents a value that can be stored in a simple variable. If we apply this test to each of the nouns that remain in our list, we can eliminate date, year, make, model, name, address: estimated labor charges, estimated parts charges, make, model, name, sales tax, telephone number, total estimated charges and year. These are all simple string or numeric values that can be stored in variables. Here is the updated list of potential classes:

| address | foreign-car-parts-library | PhoneNumber |
| date | make | address |
| year | model | service-quote |
| car | manufacturer | date |
| customer | model | telephone-number |
| estimated-labor-charges | name | total-estimated-charges |
| | name | year |

As you can see from the list, we have eliminated everything except cars, customer, and service quote. This means that in our application, we will need classes to represent cars, customers, and service quotes. Ultimately, we will write a Car class, a Customer class, and a ServiceQuote class.

## Identifying Class Responsibilities

Once the classes have been identified, the next task is to identify each class's responsibilities. Class responsibilities are the things that the class is responsible for knowing. The actions that the class is responsible for doing.

When you have identified the things that a class is responsible for knowing then you have identified the class's attributes. Likewise, when you have identified the actions that a class is responsible for doing, you have identified its member functions.

It is often helpful to ask the questions “In the context of this problem, what must the class know? What must the class do?” The first place to look for the answers is in the description of the problem domain. Many of the things that a class must know and do will be mentioned. Some class responsibilities, however, might not be directly mentioned in the problem statement. Domain analysis is often required. Let’s apply this methodology to the classes we previously identified from our problem domain.

## The Customer Class

In the context of our problem domain, what must the Customer class know? The description directly mentions the following items, which are all attributes of a customer:

- the customer’s name.
- the customer’s address.
- the customer’s telephone number.

These are all values that can be represented as strings and stored in the class’s member variables. The Customer class can potentially know many other things. One mistake that can be made at this point is to identify too many things that an object is responsible for knowing. In some applications, a Customer class might know the customer’s email address. This might be appropriate if the system needs to contact the customer’s email address is used for any purpose, so we should not include it as an attribute.

Now let's identify the class' member functions.
In the context of our problem domain, what must the Customer class do? The only obvious actions are:

- create an object of the Customer class
- set and get the customer's name
- set and get the customer's address
- set and get the customer's telephone number.

From this list we can see that the Customer class will need a constructor, as well as accessor and mutator functions for each of its attributes.

## The Car Class

In the context of our problem domain, what must an object of the Car class know? The following items are all attributes of a car, and are mentioned in the problem domain:

- the car's make
- the car's model
- the car's year.

Now let's identify the class' member functions.
In the context of our problem domain, what must the car class do? Once again, the only obvious actions are the standard set of member functions that we will find in most classes (constructors, accessors, and mutators). Specifically, the actions are:

- create an object of the Car class
- set and get the car's make
- set and get the car's model
- set and get the car's year.

## The ServiceQuote Class

In the context of our problem domain, what must an object of the `ServiceQuote` class know? The problem domain mentions the following items:

- the estimated parts charges
- the estimated labor charges
- the sales tax
- the total estimated charges.

Careful thought will reveal that two of these items are the results of calculations: sales tax and total estimated charges. These items are dependent on the values of the estimated parts and labor charges. In order to avoid the risk of inconsistent data, we will not store values in member variables. Rather, we will provide member functions that calculate these values and return them. The other member functions that we will need for this class are a constructor and the accessors and mutators for the estimated parts charges and estimated labor charges attributes.

## Object Reusability

We have mentioned several advantages offered by object-oriented programming. Still another is object reusability. A class is not a stand-alone program. It is a mechanism for creating objects used by programs that need its service. Ideally, a class created for use in one program can be made general enough to be used by other programs as well. For example, if we have a class that is designed to create objects used by many different applications that have customers. The `Car` class can be designed to create objects used by many different programs that involve vehicles.

## Object-Oriented vs. Object-Based Programming

Although classes and objects form the basis of object-oriented programming, by themselves they are not sufficient to constitute true object-oriented programming. Using them might more correctly be referred to as object-based programming. When we add the ability to define relationships among different classes of objects, to create classes of objects from other classes (inheritance) and to determine the behavior of a given function depending on which object class it is given, we have a true object-oriented programming language. You will learn about these more advanced object-oriented programming features later in the book.

## Checkpoint

- 7.35 What is a problem domain?
- 7.36 When designing an object-oriented application, who should write a description of the problem domain?
- 7.37 How do you identify the potential classes in a problem domain description?
- 7.38 What two questions should you ask to determine a class's responsibilities?

7.39 Look at the following description of a problem domain:
A doctor sees patients in her practice. When a patient comes to the practice, the doctor performs one or more procedures on the patient. Each procedure that the doctor performs has a fee and a standard fee. As the patient leaves the practice, he or she sees a statement from the office manager. The statement shows the patient's name and address, as well as the procedures that were performed, and the total charge for the procedures.

Assume that you are writing an application to generate a statement that can be printed and
