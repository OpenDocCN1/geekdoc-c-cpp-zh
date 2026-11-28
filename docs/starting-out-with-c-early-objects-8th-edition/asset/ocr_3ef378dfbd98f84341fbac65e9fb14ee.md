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

# Identifying Class Responsibilities

Once the classes have been identified, the next task is to identify each class's responsibilities. Class responsibilities are

+   • the things that the class is responsible for knowing
+   • the actions that the class is responsible for doing

When you have identified the things that a class is responsible for knowing, then you have identified the class's attributes. Likewise, when you have identified the actions that a class is responsible for doing, you have identified its member functions.

It is often helpful to ask the questions “In the context of this problem, what must the class know? What must the class do?” The first place to look for the answers is in the description of the problem domain. Many of the things that a class must know and do will be mentioned. Some class responsibilities, however, might not be directly mentioned in the problem domain, so additional analysis is often required. Let’s apply this methodology to the classes we previously identified from our problem domain.

# The Customer Class

In the context of our problem domain, what must any object of the Customer class know? The description mentions the following items, which are all attributes of a customer:

+   • the customer's name
+   • the customer's address
+   • the customer's telephone number.

These are all values that can be represented as strings and stored in the class's member variables. The Customer class can potentially know many other things also. One mistake that can be made at this point is to identify too many things that an object is responsible for knowing. In some applications, for example, a Customer class might know the customer's email address. However, this particular problem domain does not mention that the customer's email address is used for any purpose, so it is not the responsibility of this class to know it, and we should not include it as an attribute.