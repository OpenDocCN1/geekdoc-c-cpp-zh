# Checkpoint

+   9.16 When you create a array of a class type, with what value will each element of the array be initialized?
+   9.17 How can you initialize an array of a class type with references to objects of the class?
+   9.18 How do you specify the class type that a `List` can hold?

# 9.5 Finding the Classes and Their Responsibilities in a Problem

When developing an object-oriented program, one of your first tasks is to identify the classes that you will need to create. Typically, your goal is to identify the different types of real-world objects that are present in the problem and then create classes for those types of objects within your application.

Over the years, software professionals have developed numerous techniques for finding the classes in a given problem. One simple and popular technique involves the following steps:

+   1. Get a written description of the problem domain.
+   2. Identify all the nouns (including pronouns and noun phrases) in the description.
+   3. Refine the list to include only the classes that are relevant to the problem.

Let's take a closer look at each of these steps.

# Writing a Description of the Problem Domain

The problem domain is the set of real-world objects, parties, and major events related to the problem. If you adequately understand the nature of the problem you are trying to solve, you can create a description of the problem domain yourself. If you do not thoroughly understand the nature of the problem, you should have an expert write the description for you.

For example, suppose we are programming an application that the manager of Joe's Automotive Shop will use to print service quotes for customers. Here is a description that an expert, perhaps Joe himself, might have written:

> Joe's Automotive Shop services foreign cars and specializes in servicing cars made by Mercedes, Porsche, and BMW. When a customer brings a car to the shop, the manager gets the customer's name, address, and telephone number. The manager then determines the make, model, and year of the car and gives the customer a service quote. The service quote shows the estimated parts charges, estimated labor charges, sales tax, and total estimated charges.

The problem domain description should include any of the following:

+   • Physical objects such vehicles, machines, or products
+   • Any role played by a person, such as manager, employee, customer, teacher, student, and so forth
+   • The results of a business event, such as a customer order or, in this case, a service quote
+   • Record-keeping items, such as customer histories and payroll records