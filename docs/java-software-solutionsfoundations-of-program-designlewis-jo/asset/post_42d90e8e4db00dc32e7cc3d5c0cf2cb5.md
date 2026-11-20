
## LISTING 9.1

```java
// ******************************************************************
//  Words.java       Author: Lewis/Loftus
//
//  Demonstrates the use of an inherited method.
// ******************************************************************

public class Words
{
   //-----------------------------------------------------------------
   //  Instantiates a derived class and invokes its inherited and
   //  local methods.
   //-----------------------------------------------------------------
   public static void main (String[] args)
   {
      Dictionary webster = new Dictionary();

      System.out.println ("Number of pages: " + webster.getPages());
      System.out.println ("Number of definitions: " +
                          webster.getDefinitions());
      System.out.println ("Definitions per page: " +
                          webster.computeRatio());
   }
}
```

## OUTPUT

Number of pages: 1500
Number of definitions: 52500
Definitions per page: 35.0

version of the parent class. A dictionary has pages, because all books have pages;
but although a dictionary has definitions, not all books do.

Inheritance relationships are often represented in UML class diagrams. Figure 9.1
shows the inheritance relationship between the Book and Dictionary classes. An
arrow with an open arrowhead is used to show inheritance in a UML diagram,
with the arrow pointing from the child class to the parent class.

## LISTING 9.2

```java
/********************************************************************
//  Book.java       Author: Lewis/Loftus
//
//  Represents a book. Used as the parent of a derived class to
//  demonstrate inheritance.
//********************************************************************

public class Book
{
   protected int pages = 1500;

   //-----------------------------------------------------------------
   //  Pages mutator.
   //-----------------------------------------------------------------
   public void setPages (int numPages)
   {
      pages = numPages;
   }

   //-----------------------------------------------------------------
   //  Pages accessor.
   //-----------------------------------------------------------------
   public int getPages ()
   {
      return pages;
   }
}
```

## The protected Modifier

As we've seen, visibility modifiers are used to control access to the members of a class. This effect extends into the process of inheritance as well. Any public method or variable in a parent class can be explicitly referenced by name in the child class and through objects of that child class. On the other hand, private methods and variables of the parent class cannot be referenced in the child class or through an object of the child class.

However, if we declare a variable with public visibility so that a derived class can reference it, we violate the principle of encapsulation. Therefore, Java provides a third visibility modifier: protected. Note that the variable pages is declared with protected visibility in the Book class. When a variable or method is

## LISTING 9.3

```java
//****************************************************************
// Dictionary.java		Author: Lewis/Loftus
//
// Represents a dictionary, which is a book. Used to demonstrate
// inheritance.
//****************************************************************

public class Dictionary extends Book
{
   private int definitions = 52500;

   //--------------------------------------------------------------
   // Prints a message using both local and inherited values.
   //--------------------------------------------------------------
   public double computeRatio ()
   {
      return (double) definitions/pages;
   }

   //--------------------------------------------------------------
   // Definitions mutator.
   //--------------------------------------------------------------
   public void setDefinitions (int numDefinitions)
   {
      definitions = numDefinitions;
   }

   //--------------------------------------------------------------
   // Definitions accessor.
   //--------------------------------------------------------------
   public int getDefinitions ()
   {
      return definitions;
   }
}
```

declared with protected visibility, a derived class can reference it. And protected visibility allows the class to retain some encapsulation properties. The encapsulation with protected visibility is not as tight as it would be if the variable or method were declared private, but it is better than if it were declared public. Specifically, a

![](img/1efaab5d34a978460f04ec9facb45c1a_473_0.png)

FIGURE 9.1 A UML class diagram showing an inheritance relationship

variable or method declared with protected visibility may be accessed by any class in the same package, in addition to being accessible by any derived classes. The relationships among all Java modifiers are explained completely in Appendix E.

> **KEY CONCEPT**
> Protected visibility provides the best possible encapsulation that permits inheritance.

In a UML diagram, protected visibility can be indicated by preceding the protected member with a hash mark (#). The pages variable of the Book class has this annotation in Figure 9.1.

Each variable or method retains the effect of its original visibility modifier. For example, the setPages method is still considered to be public in its inherited form in the Dictionary class.

Let's be clear about our terms. All methods and variables, even those declared with private visibility, are inherited by the child class. That is, their definitions exist and memory space is reserved for the variables. It's just that they can't be referenced by name. This issue is explored in more detail in section 9.4.

Constructors, however, are not inherited. Constructors are special methods that are used to set up a particular type of object, so it doesn't make sense for a class called Dictionary to have a constructor called Book. But you can imagine that a child class may want to refer to the constructor of the parent class, which is one of the reasons for the super reference, described next.

**VideoNote**
Overview of inheritance.

## The super Reference

KEY CONCEPT
A parent's constructor can be invoked using the super reference.

The reserved word super can be used in a class to refer to its parent class. Using the super reference, we can access a parent's members. Like the this reference, what the word super refers to depends on the class in which it is used.

One use of the super reference is to invoke a parent's constructor. Let's look at an example. Listing 9.4 shows a modification of the original words program from Listing 9.1. Similar to the original version, we use a class called Book2

## LISTING 9.4

```java
////////////////////////////////////////////////////////////
// Words2.java Author: Lewis/Loftus
// Demonstrates the use of the super reference.
////////////////////////////////////////////////////////////

public class Words2
{
   // Instantiates a derived class and invokes its inherited and
   // local methods.
   //
   public static void main (String[] args)
   {
      Dictionary2 webster = new Dictionary2 (1500, 52500);

      System.out.println ("Number of pages: " + webster.getPages());

      System.out.println ("Number of definitions: " +
                          webster.getDefinitions());

      System.out.println ("Definitions per page: " +
                          webster.computeRatio());
   }
}
```

## OUTPUT

Number of pages: 1500
Number of definitions: 52500
Definitions per page: 35.0

## LISTING 9.5

```java
//********************************************************************
//  Book2.java       Author: Lewis/Loftus
//
//  Represents a book. Used as the parent of a derived class to
//  demonstrate inheritance and the use of the super reference.
//********************************************************************

public class Book2
{
   protected int pages;

   //-----------------------------------------------------------------
   //  Constructor: Sets up the book with the specified number of
   //  pages.
   //-----------------------------------------------------------------
   public Book2 (int numPages)
   {
      pages = numPages;
   }

   //-----------------------------------------------------------------
   //  Pages mutator.
   //-----------------------------------------------------------------
   public void setPages (int numPages)
   {
      pages = numPages;
   }

   //-----------------------------------------------------------------
   //  Pages accessor.
   //-----------------------------------------------------------------
   public int getPages ()
   {
      return pages;
   }
}
```

(see Listing 9.5) as the parent of the derived class Dictionary2 (see Listing 9.6). However, unlike earlier versions of these classes, Book2 and Dictionary2 have explicit constructors used to initialize their instance variables. The output of the Words2 program is the same as it is for the original Words program.
