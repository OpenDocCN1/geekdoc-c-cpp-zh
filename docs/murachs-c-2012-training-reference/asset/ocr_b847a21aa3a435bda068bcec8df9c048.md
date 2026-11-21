4. Add another class named RetailCustomer that inherits the Customer class and adds a string property named HomePhone. Like the WholesaleCustomer class, the RetailCustomer class should provide a default constructor and a constructor that accepts four parameters, and it should override the GetDisplayText method so the phone number is added to the end of the string like this:
Joanne Smith, jsmith@armaco.com ph: (559) 555-1234

# Complete the code for the forms

5. Complete the event handlers for the Click events of the Save buttons on the Add Wholesale Customer and Add Retail Customer forms so they create a new customer of the appropriate type using the data entered by the user.

6. Complete the event handlers for the Click events of the Add Wholesale and Add Retail buttons on the Customer Maintenance form. These methods should create an instance of the appropriate Add Customer form and then call its GetNewCustomer method. The Customer object that's returned should be saved in a local variable of type Customer. Then, if the returned value isn't null, the customer should be added to the customer list. Since this changes the list, this should cause the data to be saved to disk and the list box to be updated, but that should be done by the HandleChange event handler.

7. Run the application to make sure it works. If you're going to continue with the next exercise, leave the solution open. Otherwise, close it.

# Exercise 14-2 Modify the CustomerList class to inherit the List<> class

This exercise builds on the Customer Maintenance application you created in exercise 14-1 by modifying the CustomerList class so it inherits the .NET Framework's List<> class.

1. If it isn't already opened, open the project in the C:\C# 2012\Chapter 14\CustomerMaintenance directory.

2. Modify the CustomerList class so it inherits the List<Customer> class instead of using a private List<> variable to hold the customer list. To do that, you can delete the Count method because it's provided by the base class. You can use the new keyword to hide some of the methods in the base class so you can use the ones that are already in this CustomerList class. And you can use the base keyword to refer to the base class whenever that's necessary. As you do this step, you may want to use figure 14-12 as a guide.