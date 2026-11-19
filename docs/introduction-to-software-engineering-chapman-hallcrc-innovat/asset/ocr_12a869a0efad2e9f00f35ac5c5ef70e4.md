note that Java does not allow either friend functions or any important non-object-oriented constructs.

Note that there is a potential “combinatorial explosion” in the number of possible test cases for classes with many member functions or many levels of inheritance. If the testing seems excessive, begin with reading the code and determining if good coding practices were used. Follow this by careful testing of those objects that you believe are the most complex (because of their internal structure or their most likely use within C++ programs).

# 6.7 GENERAL TESTING ISSUES FOR OBJECT-ORIENTED SOFTWARE

As we have seen, testing of non-object-oriented programs can be done using either white-box or black-box methods. The distinction is made between these two approaches depending on whether the selection of appropriate test cases is based on the internal structure of the code. Of course, hybrid testing methods are possible.

Software testing occurs at several stages in the life of a system; these stages are frequently called the module level, unit level, and system level. The corresponding stages for testing object-oriented programs are method-level testing (which considers individual transformation on a class), class-level testing, module-level testing, and system-level testing. (The term *module* is loosely defined as a collection of related classes and a few related functions.)

The class is the most important unit in object-oriented programming. Unfortunately, the member functions of a class (the so-called methods that are used for a class) can be combined in arbitrary ways. As such, the possibilities for testing a class are enormous, especially if the class is relatively complete in the sense that it contains many member functions, perhaps with polymorphism and operator overloading.

One view of the test process for a class is that it is a search process for the order of methods with various collections of arguments that give errors (Lorenz, 1993). A common strategy for testing of objects includes (Smith and Robson, 1992)

+   - Encapsulation
+   - Minimization
+   - Exhaustion of a depth
+   - Inheritance
+   - Interactive

The encapsulation strategy for testing objects makes use of the abstraction used in defining an object. Any set of abstract methods that can be legitimately applied to the abstract object should correspond to a set of legal combinations of transformations on the class.

The minimization strategy develops the smallest number of test cases for the class being tested where the errors that occur can be overridden by any child class of the tested class.