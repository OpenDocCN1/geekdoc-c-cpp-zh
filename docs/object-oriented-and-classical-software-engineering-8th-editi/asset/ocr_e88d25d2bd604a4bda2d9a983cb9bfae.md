# FIGURE 8.5 Wrapper solution to the interfacing problems of Figure 8.4.

![](bbox=[0.063, 0.133, 0.497, 0.596])

# FIGURE 8.6 The adapter design pattern.

![](bbox=[0.533, 0.133, 0.927, 0.563])

# 8.6.2 Adapter Design Pattern

Generalizing the solution of Figure 8.5 leads to the adapter design pattern shown in Figure 8.6 (Gamma, Helm, Johnson, and Vlissides, 1995). In this figure, the names of abstract classes and their abstract (virtual) methods are in sans serif italics. (An abstract class is a class that cannot be instantiated, although it can be used as a base class. An abstract class usually contains at least one abstract method, that is, a method with an interface but without an implementation.) Method request is defined as an abstract method of class Abstract Target. It is then implemented in (concrete) class Adapter to send message specificRequest to an object of class Adaptee. This solves the implementation incompatibilities. Class Adapter is a concrete subclass of abstract class Abstract Target, as reflected by the open arrow denoting inheritance in Figure 8.6.

Figure 8.6 depicts a general solution to the problem of permitting communication between two objects with incompatible interfaces. In fact, the adapter design pattern is even more powerful than that. It provides a way for an object to permit access to its internal implementation in such a way that clients are not coupled to the structure of that internal