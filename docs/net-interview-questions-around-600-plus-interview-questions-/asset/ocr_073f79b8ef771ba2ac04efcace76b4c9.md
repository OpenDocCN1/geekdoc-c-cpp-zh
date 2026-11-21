When we talk in terms of objects it is an entity which maps to real world domain. Object has attributes which represent the state of object and also define us behavior. By rule of object oriented programming object should be stand alone and communicate with other objects using messages or defined interface.

One object should not communicate with other object directly rather communicate through defined interfaces. Every object satisfies some “Concern” in relation to the system.

# Twist : What is Concern in AOP?

> “A concern is a particular goal, concept, or area of interest”

There are mainly two types of concern from an object perspective :

+   √ Core / Main concerns which it should satisfy and is his work.

+   √ System concerns which are not related to business functionalities but software related concerns example audit trail, Error handling, Security etc.

Ok let us try to understand this principle by some actual example.

![](bbox=[0.22, 0.35, 0.84, 0.67])

# Figure : 8.7 Customer and Audit trail relationships

Above is a class diagram which shows relationship between two classes “ClsCustomer” and “ClsAuditTrail”. “ClsCustomer” class does inserting of new customers in to database and “ClsAuditTrail” does the auditing of what is changed in the customer class.

Now there are two concerns in this project :

+   √ Customer code should not exceed than 10 lengths (Business level concern) greater

+   √ All customer data which is updated should be audited. (System level concern)

Here goes the class code. If you see the ClsCustomer implementation in the update method we have called the Audit trail implementation. If you really look from object oriented point of view we are doing something in customer class which is supposed to be not his implementation: - Audit Trail logging