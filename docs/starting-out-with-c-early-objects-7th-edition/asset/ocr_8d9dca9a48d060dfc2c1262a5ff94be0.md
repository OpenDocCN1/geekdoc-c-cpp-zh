an object of the `Point3d` class know? The problem domain mentions the following items:
* the estimated parts charges
* the estimated labor charges
* the sales tax
* the total estimated charges.

Careful thought will reveal that two of these items are the results of calculations: sales tax and total estimated charges. These items are dependent on the values of the estimated parts and labor charges. In order to avoid the risk of inconsistent data, we will not store values in member variables. Rather, we will provide member functions that calculate these values and return them. The other member functions that we will need for this class are a constructor and the accessors and mutators for the estimated parts charges and estimated labor charges attributes.

# Object Reusability

We have mentioned several advantages offered by object-oriented programming. Still another is object reusability. A class is not a stand-alone program. It is a mechanism for creating objects used by programs that need its service. Ideally, a class created for use in one program can be made general enough to be used by other programs as well. For example, if we have a class that is designed to create objects used by many different applications that have customers. The `Car` class can be designed to create objects used by many different programs that involve vehicles.

# Object-Oriented vs. Object-Based Programming

Although classes and objects form the basis of object-oriented programming, by themselves they are not sufficient to constitute true object-