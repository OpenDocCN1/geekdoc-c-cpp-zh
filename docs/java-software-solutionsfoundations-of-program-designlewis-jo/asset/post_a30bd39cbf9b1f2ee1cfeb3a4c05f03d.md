
![](img/1efaab5d34a978460f04ec9facb45c1a_486_0.png)

FIGURE 9.6 A vehicle class hierarchy

automatically have that variable because of inheritance. Any change we make to the representation of the speed of a vehicle is automatically reflected in all descendant classes. Similarly, we may declare an abstract method called fuelConsumption, whose purpose is to calculate how quickly fuel is being consumed by a particular vehicle. The details of the fuelConsumption method must be defined by each type of vehicle, but the Vehicle class establishes that all vehicles consume fuel and provides a consistent way to compute that value.

Some concepts don't apply to all vehicles, so we wouldn't represent those concepts at the Vehicle level. For instance, we wouldn't include a variable called numberOfWheels in the Vehicle class, because not all vehicles have wheels. The child classes for which wheels are appropriate can add that concept at the appropriate level in the hierarchy.

There are no restrictions as to where in a class hierarchy an abstract class can be defined. Usually they are located at the upper levels of a class hierarchy. However, it is possible to derive an abstract class from a nonabstract parent.

> KEY CONCEPT
> A class derived from an abstract parent must override all of its parent's abstract methods, or the derived class will also be considered abstract.

Usually, a child of an abstract class will provide a specific definition for an abstract method inherited from its parent. Note that this is just a specific case of overriding a method, giving a different definition than the one the parent provides. If a child of an abstract class does not give a definition for every abstract method that it inherits from its parent, then the child class is also considered abstract.

Note that it would be a contradiction for an abstract method to be modified as final or static. Because a final method cannot be overridden in subclasses, an abstract final method would have no way of being given a definition in subclasses. A static method can be invoked using the class name without declaring an object of the class. Because abstract methods have no implementation, an abstract static method would make no sense.

Choosing which classes and methods to make abstract is an important part of the design process. You should make such choices only after careful consideration. By using abstract classes wisely, you can create flexible, extensible software designs.

## Interface Hierarchies

The concept of inheritance can be applied to interfaces as well as classes. That is, one interface can be derived from another interface. These relationships can form an *interface hierarchy*, which is similar to a class hierarchy. Inheritance relationships between interfaces are shown in UML diagrams using the same connection (an arrow with an open arrowhead) as they are with classes.

**KEY CONCEPT** Inheritance can be applied to interfaces so that one interface can be derived from another.

When a parent interface is used to derive a child interface, the child inherits all abstract methods and constants of the parent. Any class that implements the child interface must implement all of the methods. There are no visibility issues when dealing with inheritance between interfaces (as there are with protected and private members of a class), because all members of an interface are public.

Class hierarchies and interface hierarchies do not overlap. That is, an interface cannot be used to derive a class, and a class cannot be used to derive an interface. A class and an interface interact only when a class is designed to implement a particular interface.

- SELF-REVIEW QUESTIONS *(see answers in Appendix N)*
- SR 9.10 Draw a UML class diagram showing an inheritance hierarchy containing classes that represent different types of food. Show some appropriate variables and method names for at least two of these classes.
- SR 9.11 What is the significance of the `Object` class?
- SR 9.12 Which is the only Java class that does not have a parent class? Explain.
- SR 9.13 What is the role of an abstract class?
- SR 9.14 Why is it a contradiction to define a `final`, `abstract` class?
- SR 9.15 What is an interface hierarchy?

## 9.4 Visibility

As we discussed earlier in this chapter, all variables and methods, even private members, that are defined in a parent class are inherited by a child class. They exist for an object of a derived class, even though they can't be referenced directly. They can, however, be referenced indirectly.

**KEY CONCEPT** Private members are inherited by the child class, but cannot be referenced directly by name. They may be used indirectly, however.

Let's look at an example that demonstrates this situation. The program shown in Listing 9.10 contains a main method that instantiates a Pizza

### LISTING 9.10

```
// *********************************************************************
//  FoodAnalyzer.java       Author: Lewis/Loftus
//
//  Demonstrates indirect access to inherited private members.
// *********************************************************************

public class FoodAnalyzer
{
   //-----------------------------------------------------------------
   //  Instantiates a Pizza object and prints its calories per
   //  serving.
   //-----------------------------------------------------------------
   public static void main (String[] args)
   {
      Pizza special = new Pizza (275);

      System.out.println ("Calories per serving: " +
         special.caloriesPerServing());
   }
}
```

### OUTPUT

Calories per serving: 309

object and invokes a method to determine how many calories the pizza has per serving due to its fat content.

The FoodItem class shown in Listing 9.11 represents a generic type of food. The constructor of FoodItem accepts the number of grams of fat and the number of servings of that food. The calories method returns the number of calories due to fat, which the caloriesPerServing method invokes to help compute the number of fat calories per serving.

The Pizza class, shown in Listing 9.12, is derived from the FoodItem class, but it adds no special functionality or data. Its constructor calls the constructor of FoodItem using the super reference, asserting that there are eight servings per pizza.

The Pizza object called special in the main method is used to invoke the method caloriesPerServing, which is defined as a public method of FoodItem. Note that caloriesPerServing calls calories, which is declared with private visibility. Furthermore, calories references the variable fatGrams and the constant CALORIES_PER_GRAM, which are also declared with private visibility.

### LISTING 9.11

```
////////////////////////////////////////
//  FoodItem.java       Author: Lewis/Loftus
//
//  Represents an item of food. Used as the parent of a derived class
//  to demonstrate indirect referencing.
////////////////////////////////////////

public class FoodItem
{
   final private int CALORIES_PER_GRAM = 9;
   private int fatGrams;
   protected int servings;

   //----------------------------------------------------------
   //  Sets up this food item with the specified number of fat grams
   //  and number of servings.
   //----------------------------------------------------------
   public FoodItem (int numFatGrams, int numServings)
   {
      fatGrams = numFatGrams;
      servings = numServings;
   }

   //----------------------------------------------------------
   //  Computes and returns the number of calories in this food item
   //  due to fat.
   //----------------------------------------------------------
   private int calories()
   {
      return fatGrams * CALORIES_PER_GRAM;
   }

   //----------------------------------------------------------
   //  Computes and returns the number of fat calories per serving.
   //----------------------------------------------------------
   public int caloriesPerServing()
   {
      return (calories() / servings);
   }
}
