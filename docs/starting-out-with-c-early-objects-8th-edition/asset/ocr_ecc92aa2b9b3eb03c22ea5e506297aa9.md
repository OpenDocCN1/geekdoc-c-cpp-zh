Figure F-8 shows a UML diagram for another class, `BankCustomer`, which contains instances of the `PersonInfo` and `BankAccount` classes as members. The relationship between the classes is shown by the connecting lines with the open diamond. The open diamond is closest to the `BankCustomer` class because it is the one that contains instances of the other classes as members.

# Figure F-8

![](bbox=[0.206, 0.235, 0.786, 0.768])

# Showing Protected Members

Chapter 11 of the text introduces inheritance, showing how to derive new classes from existing classes.

If a class is going to serve as a base class from which other classes are derived, it is often desirable to designate some of its memebers as `protected`, rather than `public` or `private`. Protected class members may be denoted in a UML diagram with the `#` symbol. Figure F-9 shows a UML diagram for a class with three protected members.