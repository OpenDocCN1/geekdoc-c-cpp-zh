# 19.2.8 Method Resolution

When you are using inheritance, it is possible for you to create types for which there are multiple different method implementations. It is critical that you understand how Scala will determine which of the method implementations to use when the method is called on an object.

If the method is defined in the class or object the object was created from, that is the version that will be used. If it was not defined there, a version in one of the supertypes will be used. It will look at the supertypes beginning with the last one in the list. If it is not in the last type, it will try anything that type inherits from before going to the earlier elements of the list. This conversion from the full inheritance structure to a list of types to check through is called linearization. One caveat is that if the type appears multiple times, the last one by order of appearance in the resolution list is used.

Let us consider the type Father defined above. The linearization for the two approaches is actually the same. In the first case, if you list all the types from the end of the list back, ignoring repeats you get Father, Male, Parent, Parent, and Person. The first instance of Person is removed leaving us with Father, Male, Parent, and Person. In the second approach, starting from the end goes directly to Father, Male, Parent, and Person.

# Why Linearize?

Being able to inherit from many things is called MULTIPLE INHERITANCE and it is only allowed in some languages. C++ being the most notable case. However, it leads to many complications that many newer languages have chosen to avoid. In the case of Scala, you only get single inheritance from classes and multiple inheritance is only allowed with traits.

The reason you are not allowed to do this with classes is that the semantics of inheriting from a class is to get a full copy of everything in that class in the subclass. With that in mind, consider the problems that are created by the UML diagram shown in figure 19.4. This situation is called the DIAMOND PROBLEM.

The C++ language follows the rule of full inclusion of superclasses in subclasses which illustrates how bad this problem can be. Using this rule, types B and C get full copies of A in them. Then D has a full copy of B and C, meaning it has two full copies of A, a situation that is clearly problematic. (C++ includes a construct called virtual inheritance that can take this down to one copy.) Imagine you make an instance of type D and try to use the variable a, or call the methods foo or bar. Which one would it use? What code would be executed? D inherits those methods from two places and, in the case of bar, the code for the two can be different.

In C++, the programmer has to specify which of the supertypes to use in this situation. In Scala (and Perl and Python), the supertypes are "linearized" so that there is a specific order in which they are checked to resolve a method call. That removes any ambiguity. Other languages, such as Java, make it impossible to inherit multiple implementations or data values and this type of problem can not arise.