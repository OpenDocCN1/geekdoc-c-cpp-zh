# The Entity Data Model

At the top of figure 24-15, you can see the Entity Data Model that was created for the Customer Maintenance application by default. In addition to a Customer entity, it includes a State entity. As you’ll see in the code for the Add/Modify Customer form, this entity is used as the source of data for the combo box on the form.

As this diagram shows, the State entity has a one-to-many relationship with the Customer entity. Because of that, this entity includes a navigation property that provides access to the related customers. In addition, the Customer entity includes a navigation property for the State entity that provides access to the state for the customer.

Notice that the name of the navigation property in the Customer entity is State1. That’s because the Customer entity already contains a property named State. To make it easier to understand the code for this application, I changed the names of both of these properties. You can see the result in the second diagram in this figure. Here, the State property has been renamed StateCode, and the State1 navigation property has been renamed State.

Because I left the Pluralize or Singularize Generated Object Names option checked when I created this model with the wizard, the Customer and State entities have been given singular names. Also, the navigation properties have been given plural or singular names, based on whether they refer to a single instance or a collection.

# The code for the MMABooksEntity class

Figure 24-15 also shows the code for the MMABooksEntity class used by this application. It consists of a single statement that creates an instance of the object context. I’ve used a class for this so the object context can be accessed by both the Customer Maintenance and Add/Modify Customer forms. Notice here that the MMABooksEntity class is declared as static. That way, the forms can refer to the object context without instantiating the class.