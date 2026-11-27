# # CHAPTER 15 Inheritance, Polymorphism, and Virtual Functions

+   - 15.1 What Is Inheritance?
+   - 15.2 Protected Members and Class Access
+   - 15.3 Constructors and Destructors in Base and Derived Classes
+   - 15.4 Redefining Base Class Functions
+   - 15.5 Class Hierarchies
+   - 15.6 Polymorphism and Virtual Member Functions
+   - 15.7 Abstract Base Classes and Pure Virtual Functions
+   - 15.8 Multiple Inheritance

# ## 15.1 What Is Inheritance?

**CONCEPT:** Inheritance allows a new class to be based on an existing class. The new class inherits all the member variables and functions (except the constructors and destructor) of the class it is based on.

# ### Generalization and Specialization

In the real world you can find many objects that are specialized versions of other more general objects. For example, the term “insect” describes a very general type of creature with numerous characteristics. Because grasshoppers and bumblebees are insects, they have all the general characteristics of an insect. In addition, they have special characteristics of their own. For example, the grasshopper has its jumping ability, and the bumblebee has its stinger. Grasshoppers and bumblebees are specialized versions of an insect. This is illustrated in Figure 15-1.