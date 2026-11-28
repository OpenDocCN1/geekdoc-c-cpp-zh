Now let's identify the class member functions. In the context of our problem domain, what must the car class do? Once again, the only obvious actions are the standard member functions we find in most classes: constructors, accessors, and mutators. Specifically, the actions are:

+   - create an object of the Car class
+   - set and get the car's make
+   - set and get the car's model
+   - set and get the car's year

Figure 7-12 shows a UML class diagram for the Car class at this point.

# Figure 7-12

![](bbox=[0.36, 0.332, 0.625, 0.55])

# The ServiceQuote Class

In the context of our problem domain, what must an object of the serviceQuote class know? The problem domain mentions the following items:

+   - the estimated parts charges
+   - the estimated labor charges
+   - the sales tax
+   - the total estimated charges.

Careful thought will reveal that two of these items are the results of calculations: sales tax and total estimated charges. These items are dependent on the values of the estimated parts and labor charges. In order to avoid the risk of holding stale data, we will not store these values in member avariables. Rather, we will provide member functions that calculate these values and return them. The other member functions that we will need for this class are a constructor and the accessors and mutators for the estimated parts charges and estimated labor charges attributes.