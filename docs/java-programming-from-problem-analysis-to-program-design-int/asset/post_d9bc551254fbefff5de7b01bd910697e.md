
## QUICK REVIEW

- 1. A `class` is a collection of a specific number of components.
- 2. Components of a `class` are called the members of the class.
- 3. Members of a `class` are accessed by name.
- 4. In Java, `class` is a reserved word, and it defines only a data type; no memory is allocated.
- 5. Members of a class are classified into four categories. The three typically used categories are `private`, `protected`, or `public`.
- 6. The `private` members of a class are not directly accessible outside the class.
- 7. The `public` members of a class are accessible outside the class.
- 8. The `public` members are declared using the modifier `public`.
- 9. The `private` members are declared using the modifier `private`.
- 10. A member of a class can be a method, a variable, or an inner class.
- 11. If any member of a class is a variable, it is declared like any other variable.
- 12. In Java, a `class` is a definition.
- 13. Non-`static` variables of a `class` are called instance variables of that `class`.
- 14. Non-`static` methods of a class are called instance methods.
- 15. Constructors permit the data members to be initialized when an object is declared.
- 16. The name of a constructor is the same as the name of the class.
- 17. A class can have more than one constructor.
- 18. A constructor without parameters is called the default constructor.
- 19. Constructors automatically execute when a class object is created.
- 20. In a UML class diagram, the top box contains the name of the class. The middle box contains the data members and their data types. The bottom box contains the methods' names, parameter list, and return type. A + (plus) sign in front of a member indicates that the member is a `public` member; a - (minus) sign indicates that this is a `private` member. The # symbol before a member name indicates that the member is a `protected` member.
- 21. In shallow copying, two or more reference variables of the same type refer to the same object.
- 22. In deep copying, each reference variable refers to its own object.
- 23. A reference variable follows the same scope rules as other variables.
- 24. A member of a class is local to the class.
- 25. You access a `public class` member outside the `class` through the reference variable name or the `class` name (for `static` members) and the member access operator (.).

- 26. The copy constructor executes when an object is instantiated and initialized using an existing object.
- 27. The method toString is a public value-returning method. It does not take any parameters and returns the address of a String object.
- 28. The methods print, println, and printf output the string created by the method toString.
- 29. The default definition of the method toString creates a String that is the name of the object's class name followed by the object's hash code.
- 30. The modifier static in the heading of the method of a class specifies that the method can be invoked by using the name of the class.
- 31. If a data member of a class is declared using the modifier static, that data member can be invoked by using the name of the class.
- 32. static data members of a class exist even when no object of the class type is instantiated. Moreover, static variables are initialized to their default values.
- 33. Finalizers automatically execute when a class object goes out of scope.
- 34. A class can have only one finalizer, and the finalizer has no parameters.
- 35. The name of the finalizer is finalize.
- 36. A method of a class that only accesses (that is, does not modify) the value(s) of the data member(s) is called an accessor method.
- 37. A method of a class that modifies the value(s) of the data member(s) is called a mutator method.
- 38. Java implicitly uses the reference this to refer to both the instance variables and the methods of a class.
- 39. Classes that are defined within another class are called inner classes.
- 40. A data type that specifies the logical properties without the implementation details is called an abstract data type (ADT).

## EXERCISES

- 1. Mark the following statements as true or false:
  - a. The instance variables of a class must be of the same type.
  - b. The methods of a class must be public.
  - c. A class can have more than one constructor.
  - d. A constructor can return a value of the int type.
  - e. An accessor method of a class accesses and modifies the data members of the class.

- 2. Figure 8-25 gives the UML class diagram of a class. Answer the following questions.

![](img/385f0ac1812333f7bf8ea10e955cbe13_576_0.png)

### FIGURE 8-25 UML diagram

  - a. What is the name of the class?
  - b. What are the instance variables?
  - c. What are the methods?
  - d. What are the private members?
  - e. What are the public members?

- 3. Find the syntax errors in the definition of the following class:

```
public class AA
{
   private int x;
   private int y;

   public void print()
   {
      System.out.println(x + " " + y);
   }
   public int sum()
   {
      return x + y;
   }
}
```

```
public AA()
{
    x = 0;
    y = 0;
}

public int AA(int a, int b)
{
    x = a;
    y = b;
}

}
```

- 4. Find the syntax errors in the definition of the following class:

```
public class BB
{
    private int one;
    private int two;

    public boolean equal()
    {
        return (one == two);
    }

    public print()
    {
        System.out.println(one + "" + two);
    }

    public BB(int a, int b)
    {
        one = a;
        two = b;
    }

}
```

- 5. Consider the definition of the following class:

```
class CC
{
    private int u;
    private int v;
    private double w;

    public CC()        //Line 1
    {
    }

    public CC(int a)   //Line 2
    {
    }
}
```

```
public CC(int a, int b)    //Line 3
{
}
public CC(int a, int b, double d)  //Line 4
{
}
}
```

  - a. Give the line number containing the constructor that is executed in each of the following declarations:
    - i. CC one = new CC();
    - ii. CC two = new CC(5, 6);
    - iii. CC three = new CC(2, 8, 3.5);
  - b. Write the definition of the constructor in Line 1 so that the instance variables are initialized to 0.
  - c. Write the definition of the constructor in Line 2 so that the instance variable u is initialized according to the value of the parameter, and the instance variables v and w are initialized to 0.
  - d. Write the definition of the constructor in Line 3 so that the instance variables u and v are initialized according to the values of the parameters a and b, respectively, and the instance variable w is initialized to 0.0.
  - e. Write the definitions of the constructors in Line 4 so that the instance variables u, v, and w are initialized according to the values of the parameters a, b, and d, respectively.

- 6. What is a constructor? Why would you include a constructor in a class?
- 7. Suppose that Automobile is the name of a class. What is the name of a constructor of this class?
- 8. What is the return type of a constructor?
- 9. How many default constructors can a class have?
- 10. What are some of the differences between a method and a constructor?
- 11. Suppose that c1 and c2 are reference variables of type Clock. What is the effect of each of the following statements?
  - a. c1 = new Clock();
  - b. c2 = new Clock(5, 12, 30);
  - c. c1.setTime(3, 24, 36);
  - d. c2.setHours(9);
- 12. Consider the UML diagram of the class given in Figure 8-25. Suppose that myState is a reference variable of the class type given in this figure. Answer the following questions:
  - a. Write a statement to instantiate the object myState with the values "Alaska", 626932, and 586412.00, respectively.
  - b. Write a statement that outputs the value of the instance variable name of the object myState.
  - c. Write a statement that changes the value of the instance variable population of the object myState to 627000.

- 13. Explain why we need both public and private members in a class?

- 14. Write a Java statement that creates the object mysteryClock of the Clock type and initializes the instance variables hr, min, and sec of mysteryClock to 7, 18, and 39, respectively.

- 15. Given the statements:

```
Clock firstClock = new Clock(2, 6, 35);
Clock secondClock = new Clock(6, 23, 17);
firstClock = secondClock;
```

what is the output of the following statements?

```
firstClock.print();
System.out.println();
secondClock.print();
System.out.println();
```

- 16. Consider the following declarations:

```
public class XClass
{
   private int u;
   private double w;
   public XClass()
   {
   }
   public XClass(int a, double b)
   {
   }
   public void func()
   {
   }
   public void print()
   {
   }
}
```

```
XClass x = new XClass(10, 20.75);
```

  - a. How many members does class XClass have?
  - b. How many private members does class XClass have?
