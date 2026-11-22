
The anonymous block program simply passes a copy of one instance to the other on line 32. This is the preferred approach when you write OO programs. You swap them when the equals function returns 1 (which means true). The function returns true when the actual parameter isn't greater than the base instance. This sorts the instances in ascending order.

You get the following output:

```
[Harry Potter 1] [Harry Potter]
[Harry Potter 1] [Hermione Granger]
[Harry Potter 1] [Ron Weasley]
[Harry Potter 1] [Severus Snape]
[Harry Potter 2] [Hermione Granger]
[Harry Potter 4] [Cedric Diggory]
[Harry Potter 5] [Harry Potter]
[Harry Potter 5] [Luna Lovegood]
```

If you change the IF block to check for 0 (or false), like this

```
32      IF objects(i).equals(objects(j)) = 0 THEN
33          swap(objects(i), objects(j));
34      END IF;
```

you get a descending sort like

```
[Harry Potter 5] [Luna Lovegood]
[Harry Potter 5] [Harry Potter]
[Harry Potter 4] [Cedric Diggory]
[Harry Potter 2] [Hermione Granger]
[Harry Potter 1] [Severus Snape]
[Harry Potter 1] [Ron Weasley]
[Harry Potter 1] [Hermione Granger]
[Harry Potter 1] [Harry Potter]
```

This section has demonstrated how to compare objects by using the MAP member function or ORDER member function. You've seen how to leverage both while working with transient object instances.

## Review Section

This section has described the following points about the basics of using objects.

- Oracle Database 12c qualifies object types as persistent objects or transient objects, and further qualifies persistent objects as stand-alone objects or embedded objects. You deploy stand-alone objects in tables, embedded objects in other object types, and transient objects in PL/SQL blocks.

- Only persistent object types have unique object identifiers.

- Object types share the same name space as tables, views, synonyms, functions, procedures, and packages. Only database triggers have a separate name space.

- You declare an object type like a package with prototype functions and procedures, but object types have three specialized functions—CONSTRUCTOR, MAP, and ORDER.

- Object type CONSTRUCTOR functions may have parameters, but they must use both the name and data type of the object type's attributes, and they return an instance of the object type.

- You can create instances of an object type when you append the INSTANTIABLE clause.

- You can create a type dependent of an object type when you append the NOT FINAL clause to it; otherwise, you can't create type dependents or subtypes.

- The current instance is known by the case-insensitive SELF keyword, which is equivalent to case-sensitive this in Java.

- Object types can contain only MEMBER (instance) and STATIC functions and procedures.

- You can white list object types with Oracle Database 12c's new ACCESSIBLE BY clause.

- You implement an object type with an object body, and an object body can contain only MEMBER and STATIC functions and procedures.

- You should implement getters to retrieve attribute values and setters to set and/or modify attribute values.

- You can use either a MAP function or an ORDER function for object instance equality comparisons, but the ORDER function is the preferred and most OOP-like solution.

## Inheritance and Polymorphism

Object-oriented programming languages demand a change in thinking, but sometimes you may find yourself asking why they demand a change in thinking. I believe inheritance and polymorphism are the reasons why you need to think differently. The foregoing part of this chapter explains the mechanics of building object types as libraries. You can also build packages by developing a collection of functions and procedures. While building libraries of object types requires more effort and design than building packages, the return on your investment of time is their extensibility.

Objects are extensible because you can add to their capabilities by building subclasses. Subclasses inherit the behaviors of other classes, which become known as superclasses. Subclasses can also override the behaviors of their superclass by creating methods to replace superclass members. The idea that subclasses extend and change behaviors of their superclasses is termed morphing. Polymorphism is the process of multiple subclasses inheriting the behaviors of superclasses.

The classic example of polymorphism is a generalized class that defines a vehicle. You can develop specializations of the vehicle class by building car, motorcycle, truck, and van subclasses. These subclasses extend the general attributes and methods provided by the vehicle class and, in some cases, provide overriding methods. The specialized methods manage the differences between driving a car or riding a motorcycle, and they serve as an example of why you develop subclasses. When the vehicle class is subclassed, the vehicle class is promoted and called a superclass.

Objects inherit and polymorphic behaviors by extending base behaviors in an organized tree called an object hierarchy. Object hierarchies contain libraries of object types, which are reusable programming units (or, in the OOP lexicon, reusable code artifacts).

Reusability has many facets. Using static functions and procedures to exchange information between class instances enables you to position reusable class components. These static structures have general use across all or many class instances and support sharing function and variable states.

Subclasses are created according to two patterns: single inheritance and multiple inheritance. Single-tree OOP, such as Java, support the single-inheritance model. C++ supports a multiple-inheritance model. PL/SQL uses a single-inheritance model. Figure 11-2 shows conceptually what the single-inheritance model looks like.

While the semantics of Java and PL/SQL support only the single-inheritance model, you can use the OOP principle of aggregation to overcome this limitation. Inheritance is a specialized form of aggregation, which you can implement without much effort. Ordinary aggregation is more complex and requires you to

- Declare a class variable of another class
- Instantiate an instance of the embedded other class
- Develop method wrappers that redirect action to the embedded class instance methods

You can implement inheritance and aggregation in the same class. Together, they mimic the multiple-inheritance model.

Inheritance means that you define a class as a child of a parent class—a subclass of a class. When you create an instance of the subclass, you get an instance that has the behaviors of the parent class and subclass. If a subclass provides a method that has the same name as a parent class method, the subclass method overrides the parent class method. This means that when you call the method (function or procedure), it will implement the subclass method, not the parent class method.

The power of OOP exists in extending generalized behaviors and organizing variables and functions into real-world object types. You have learned how to build and access object types and instances of objects. In the next sections, you will learn how to extend general classes into subclasses.

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_510_0.png)

FIGURE 11-2. Single-inheritance UML model

## Declaring Subclasses

Subclasses require a bit of new and very specific Oracle vocabulary. Unlike the Java programming language, where a subclass extends behavior, Oracle object types develop their implementation under the superclass. This really means the same thing—subclasses extend behavior. The UNDER keyword is consistent with the mental image you may have formed from Figure 11-2.

You must state that a member method is an overriding behavior by putting the OVERRIDING keyword in front of the MEMBER (or instance) function or procedure. While this is also a departure from how you override methods in Java, it does improve the clarity of definition. This is especially true when you inspect the declaration of an object type in the database catalog. If you started with Java, the syntax may require an adjustment.

There are several restrictions that apply to subtypes. You can't override type attributes, which means you don't list them when you declare the subtype. If you forget the rule, the compiler reminds you with a PLS-00410 error. The PLS-00410 error is adequate but was really developed for duplication when you create a record type. The message is “Duplicate fields in RECORD, TABLE or argument list are not permitted.” The error means that an object type and all subtypes share a formal parameter list (aka argument list). Subtypes can implement the same attributes implemented by sibling subtypes but not the same attributes implemented by the parent class. A sibling subtype is one that is directly subclassed from the same parent class.

The MAP and ORDER member functions are elements of the formal parameter list. They are only implemented in the object type. This limitation means that you must kludge comparative validation of subtypes by implementing another member function for comparisons. Alternatively, you can coerce the parent MAP or ORDER function to all subtypes. This type of coupling requires that you maintain both when changing either. Subtypes can call the MAP or ORDER member function for base object comparison and then the member function performs a supplemental subtype comparison.

The compiler raises a PLS-00154 error when you attempt to put a MAP or ORDER function in a subtype where the parent already has one. This error is also triggered because of the shared formal parameter list.

The example shown next extends the behavior of the order_comp object presented in the section “Comparing with the ORDER Member Function” earlier in this chapter. It is critical that you confirm that the parent object type is declared and valid in your schema before you try to create a subclass. Next, you will see how to create a subclass and override a method, which in this case is a member function.

You declare the order_subcomp object type as follows:

```
You can add new attributes to subtype provided they're not in the parent type.
CREATE OR REPLACE TYPE order_subcomp UNDER order_comp
(
  subtitle VARCHAR2(20)
,
  CONSTRUCTOR FUNCTION order_subcomp
  (who VARCHAR2, movie VARCHAR2, subtitle VARCHAR2)
  RETURN SELF AS RESULT
)
OVERRIDING MEMBER FUNCTION to_string
INSTANTIABLE FINAL;
/
ORDER is a keyword designating a subtype extends a type.
The subtype name must match the constructor function name.
RETURN SELF AS RESULT
The subtype adds a new parameter to the list.
OVERRIDING is a keyword designating a subtype specific functional behavior.
```
