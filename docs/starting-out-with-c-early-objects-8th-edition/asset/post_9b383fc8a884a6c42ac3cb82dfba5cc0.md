
Notice that some of the nouns are repeated. The following lists all of the nouns without duplicating any of them.

| address | foreign cars | Porsche |
|---|---|---|
| BMW | Joe's Automotive Shop | sales tax |
| car | make | service quote |
| cars | manager | shop |
| customer | Mercedes | telephone number |
| estimated labor charges | model | total estimated charges |
| estimated parts charges | name | year |

## Refine the List of Nouns

The nouns that appear in the problem description are merely candidates to become classes. It might not be necessary to make classes for them all. The next step is to refine the list to include only the classes that are necessary to solve the particular problem at hand. Here are the common reasons that a noun can be eliminated from the list of potential classes.

## Some of the nouns really mean the same thing.

In this example, the following sets of nouns refer to the same thing:

- cars and foreign cars both refer to the general concept of a car.
- Joe's Automotive Shop and shop both refer to the same shop.

We can settle on a single class for each of these. In this example we will arbitrarily eliminate foreign cars from the list, and use the word cars. Likewise we will eliminate Joe's Automotive Shop from the list and use the word shop. The updated list of potential classes is:

| address | ~~foreign cars~~ | Porsche |
|---|---|---|
| BMW | ~~Joe's Automotive Shop~~ | sales tax |
| car | make | service quote |
| cars | manager | shop |
| customer | Mercedes | telephone number |
| estimated labor charges | model | total estimated charges |
| estimated parts charges | name | year |

## Some nouns might represent items that we do not need to be concerned with in order to solve the problem.

A quick review of the problem description reminds us of what the application should do: print a service quote. To do this, two of the potential classes we have listed are not needed.

- We can cross shop off the list because our application only needs to be concerned with individual service quotes. It doesn’t need to work with or determine any company-wide information. If the problem description asked us to keep a total of all the service quotes, then it would make sense to have a class for the shop.
- We will also not need a class for the manager because the problem statement does not ask us to process any information about the manager. If there were multiple shop managers, and the problem description asked us to record which manager wrote each service quote, it would make sense to have a class for the manager.

The updated list of potential classes at this point is:

| address | foreign cars | Porsche |
|---|---|---|
| BMW | Joe's Automotive Shop | sales tax |
| car | make | service quote |
| cars | manager | shop |
| customer | Mercedes | telephone number |
| estimated labor charges | model | total estimated charges |
| estimated parts charges | name | year |

## Some of the nouns might represent objects, not classes.

We can eliminate Mercedes, Porsche, and BMW as classes because, in this example, they all represent specific cars, and can be considered instances of a single cars class. Also, we can eliminate the word car from the list. In the description it refers to a specific car brought to the shop by a customer. Therefore, it would also represent an instance of a cars class. At this point the updated list of potential classes is:

| address | foreign cars | Porsche |
|---|---|---|
| BMW | Joe's Automotive Shop | sales tax |
| car | make | service quote |
| cars | manager | shop |
| customer | Mercedes | telephone number |
| estimated labor charges | model | total estimated charges |
| estimated parts charges | name | year |

## Some of the nouns might represent simple values that can be stored in a variable and do not require a class.

Remember, a class contains attributes and member functions. Attributes are related items stored within a class object that define its state. Member functions are actions or behaviors the class object can perform. If a noun represents a type of item that would not have any identifiable attributes or member functions, then it can probably be eliminated from the list. To help determine whether a noun represents an item that would have attributes and member functions, ask the following questions about it:

- Would you use a group of related values to represent the item’s state?
- Are there any obvious actions to be performed by the item?

If the answers to both of these questions are no, then the noun probably represents a value that can be stored in a simple variable. If we apply this test to each of the nouns that remain in our list, we can conclude that the following are probably not classes: address, estimated labor charges, estimated parts charges, make, model, name, sales tax, telephone number, total estimated charges and year. These are all simple string or numeric values that can be stored in variables.

Here is the updated list of potential classes:

| address | foreign cars | Porsche |
|---|---|---|
| BMW | Joe's Automotive Shop | sales tax |
| car | make | service quote |
| cars | manager | shop |
| customer | Mercedes | telephone number |
| estimated labor charges | model | total estimated charges |
| estimated parts charges | name | year |

As you can see from the list, we have eliminated everything except cars, customer, and service quote. This means that in our application, we will need classes to represent cars, customers, and service quotes. Ultimately, we will write a Car class, a Customer class, and a serviceQuote class.

## Identifying Class Responsibilities

Once the classes have been identified, the next task is to identify each class's responsibilities. Class responsibilities are

- the things that the class is responsible for knowing
- the actions that the class is responsible for doing

When you have identified the things that a class is responsible for knowing, then you have identified the class's attributes. Likewise, when you have identified the actions that a class is responsible for doing, you have identified its member functions.

It is often helpful to ask the questions “In the context of this problem, what must the class know? What must the class do?” The first place to look for the answers is in the description of the problem domain. Many of the things that a class must know and do will be mentioned. Some class responsibilities, however, might not be directly mentioned in the problem domain, so additional analysis is often required. Let’s apply this methodology to the classes we previously identified from our problem domain.

## The Customer Class

In the context of our problem domain, what must any object of the Customer class know? The description mentions the following items, which are all attributes of a customer:

- the customer's name
- the customer's address
- the customer's telephone number.

These are all values that can be represented as strings and stored in the class's member variables. The Customer class can potentially know many other things also. One mistake that can be made at this point is to identify too many things that an object is responsible for knowing. In some applications, for example, a Customer class might know the customer's email address. However, this particular problem domain does not mention that the customer's email address is used for any purpose, so it is not the responsibility of this class to know it, and we should not include it as an attribute.

Now let's identify the class's member functions. In the context of our problem domain, what must the Customer class do? The only obvious actions are:

- create an object of the customer class
- set and get the customer's name
- set and get the customer's address
- set and get the customer's telephone number.

From this list we can see that the customer class will need a constructor, as well as accessor and mutator functions for each of its attributes.

Figure 7-11 shows a UML class diagram for the Customer class. Notice that the diagram looks like a simple rectangle with three parts. The top section holds the name of the class. The middle section lists the class attributes, that is, its member variables. The bottom section lists its member functions. The minus sign to the left of each attribute indicates that it is private. The plus sign to the left of each function indicates that it is public. Each attribute name is followed by a colon and its data type. Each function name is followed by a set of parentheses. If the function accepts any arguments, its parameters will be listed inside these parentheses, along with the data type of each one. After the parentheses is a colon, followed by the function's return type. More information on class UML diagrams can be found in Appendix F.

## Figure 7-11

![](img/34e6087a6b084e502c9233c5b61bc3ee_507_0.png)

## The Car Class

In the context of our problem domain, what must an object of the car class know? The following items are all attributes of a car, and are mentioned in the problem domain:

- the car's make
- the car's model
- the car's year
