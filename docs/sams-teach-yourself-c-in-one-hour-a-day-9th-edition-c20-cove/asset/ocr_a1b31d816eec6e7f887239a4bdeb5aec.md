![](bbox=[0.14, 0.05, 0.85, 0.38])

Figure 10.1 Inheritance between classes.

# Inheritance and Derivation

Figure 10.1 shows a diagrammatic relationship between a base class and its derived classes. It might not be easy right now to visualize what a base class or a derived class could be. Try to understand that a derived class inherits from the base class and in that sense is a base class (just as Tom is a Smith).

# Note

> The “is-a” relationship between a derived class and its base class is applicable only to public inheritance. This lesson starts with public inheritance to help you understand the concept of inheritance using the most frequent form of inheritance before moving on to private or protected inheritance.

To make understanding this concept easy, think of a base class Bird. Classes derived from Bird include the classes Crow, Parrot, and Kiwi. A Bird class would define the most basic attributes of a bird, such as “is feathered,” “has wings,” “lays eggs,” “can fly,” and so on. Derived classes such as Crow, Parrot, and Kiwi inherit these attributes to customize them. (For example, a Kiwi class that represents a flightless bird would contain no implementation of fly().) Table 10.1 demonstrates a few more examples of inheritance.

# Table 10.1 Examples of Public Inheritance Taken from Daily Life