# CHAPTER EIGHT

relationship, you can tell which class is the base class and which is the derived class by using the two classes in a sentence with the phrase "is a." A derived class always "is a" case or instance of the more general base class. For example, a Tree class may be a base class to an Evergreen class. Every Evergreen "is a" Tree; however, it is not true that every Tree is an Evergreen. Thus, Tree is the base class and Evergreen is the derived class. Similarly, a CommissionEmployee "is an" Employee—not always the other way around—so Employee is the base class and CommissionEmployee is derived.

You can use the terms superclass and subclass as synonyms for base class and derived class. Thus, Evergreen can be called a subclass of the Tree superclass. You also can use the terms parent class and child class. A CommissionEmployee is a child of the Employee parent. Use the pair of terms with which you are most comfortable; all of these terms will be used interchangeably in this book.

As an alternative way to discover which of two classes is the base class and which is the derived class, you can try saying the two class names together (although this technique might not work with every superclass-subclass pair). When people say their names together in the English language, they state the more specific name before the all-encompassing family name, such as "Ginny Kroening." Similarly, with classes, the order that "makes more sense" is the child-parent class. Thus, because "Evergreen Tree" makes more sense than "Tree Evergreen," you can deduce that Evergreen is the child class.

> It also is convenient to think of a derived class as building upon its base class by providing the "adjectives" or additional descriptive terms for the "noun." Frequently, the names of derived classes are formed in this way, as in CommissionEmployee.

Finally, you usually can distinguish base classes from their derived classes by size. Although it is not required, a derived class is generally larger than a base class, in the sense that it usually has additional fields and methods. A subclass description may look small, but any subclass contains all of its superclass's fields and methods as well as its own more specific fields and methods.

> Do not think of a subclass as a "subset" of another class—in other words, possessing only parts of its superclass. In fact, a derived class usually contains more than its parent

A derived class can be further extended. In other words, a subclass can have a child of its own. For example, after you create a Tree class and derive Evergreen, you might derive a Spruce class from Evergreen. Similarly, a Poodle class might derive from Dog, Dog from DomesticPet, and DomesticPet from Animal. The entire list of parent classes from which a child class is derived constitutes the ancestors of the subclass.

> After you create the Spruce class, you might be ready to create Spruce objects. For example, you might create theTreeInMyBackYard, or you might create an array of 1000 Spruce objects for a tree farm.