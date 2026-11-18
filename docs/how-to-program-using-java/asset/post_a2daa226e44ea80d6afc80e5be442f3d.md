
```java
import htpj.*;

public class CricketingDucks
{
    private String name;

    private int innings;
    private int notOuts;
    private int runsScored;

    private int wickets;
    private int runsConceded;

    public CricketingDucks ()
    {
        innings = 0;
        notOuts = 0;
        runsScored = 0;
        wickets = 0;
        runsConceded = 0;
    }

    public void enterStats ()
    {
        System.out.print ("Enter name: ");
        name = Console.readString ();

        System.out.print ("Enter number of innings: ");
        innings = Console.readInt ();
        System.out.print ("Enter runs scored: ");
        runsScored = Console.readInt ();
        System.out.print ("Enter not outs: ");
        notOuts = Console.readInt ();
        System.out.print ("Enter wickets taken: ");
        wickets = Console.readInt ();
        System.out.print ("Enter runs conceded: ");
        runsConceded = Console.readInt ();
    }

    public String toString ()
    {
        String stats = "*** Stats for " + name + " ***";
        stats += "\nInnings      : " + innings;
        stats += "\nRuns scored  : " + runsScored;
        stats += "\nNot-outs     : " + notOuts + "\n";
        stats += "\nWickets taken : " + wickets;
        stats += "\nRuns conceded: " + runsConceded;
        stats += "\n**************************";

        return stats;
    }

    public void printNeatly ()
    {
        System.out.println (toString ());
    }
}
```

```java
public static void main(String args[])
{
    CricketingDucks cd = new CricketingDucks ();
    cd.enterStats ();
    cd.printNeatly ();
}
}
```

![](img/88ab59a8a914ad6d2054af193af2fe40_167_0.png)

- 11.1 Bruce's Borrower class would be much more usable if it were possible to assign values to the attributes in the first place! Write some methods to do this – you might even consider using the constructor for part of this exercise.

- 11.2 Now extend the class again so that the user can enter values at the command line. Do this with interactive input, which we saw in Chapter 9.

- 11.3 Buddy's aim is to create a program that will work out the duck's batting and bowling averages. Extend the class with a method that calculates the bowling average (the number of runs conceded divided by the number of wickets). Remember to extend the toString method to contain this new value, and use the main method to test your new method.

- 11.4 Following the same procedure, add a method to calculate the batting average. This is the number of runs divided by the number of completed innings (the number of innings less the number of not out innings).

- 11.5 Now write a program that makes use of the class. The program should read in values for each of the attributes and should display the bowling and batting averages.

![](img/88ab59a8a914ad6d2054af193af2fe40_168_0.png)

A Java class is defined in a `.java` file. This file contains the descriptions of all the attributes of the class and the descriptions and implementations of all the methods. It is customary to define the attributes as private members of the class and methods as `public`; we will see why this is important in the next chapter. It is also customary to group the private and public parts of the class together; this serves to make the class definition easier to understand.

You should now be able to create and use simple Java classes. You should also understand how to provide a class with a `main` method, a method that allows a programmer to carry out some basic testing.

The idea of data hiding has been mentioned in this chapter, and will be examined again in *Chapter 13*. Before then, however, we will look at reusing objects that we have defined in programs, or even other classes!

![](img/88ab59a8a914ad6d2054af193af2fe40_168_1.png)

## Chapter 12 classes and Objects

## CAKE Recipe Ingredients

## Recipe small cakes

![](img/88ab59a8a914ad6d2054af193af2fe40_169_0.png)

![](img/88ab59a8a914ad6d2054af193af2fe40_170_0.png)

You've now seen quite a lot of Java. You've seen how to create a class and how to create instances of the class (objects), and how to use these objects in very simple programs. This has all been a bit informal, though, so the time has come to have a proper look and to get some practice in writing your own programs. This chapter and the last one start you on the way to doing that.

You might want to go and take a quick look again at Chapter 6 when we had a first look at how to declare and use a class in Java, and at the chapters that have described how to do input and output. We're now going to build on those ideas to create complete object-oriented programs.

This chapter takes the basic Java statements that you have learned up to this point and shows you how the programming ideas that you have used and practised so far can be extended to produce Java programs that make use of classes and objects. After reading this chapter you will understand how to create and use objects in a Java program. You should also try to read a Java class's implementation file, understanding it, and make use of the class that the file contains in your own programs.

![](img/88ab59a8a914ad6d2054af193af2fe40_170_1.png)

There are two stages to developing an object-oriented program. The first is to define the class and the second is to develop the program that uses it. This chapter is interested in the second of these stages; we'll concentrate on reading the definition of a class (found in the `.java` file) and writing a program that uses it. We looked at the other stage in the previous chapter, of course. The ability to split programming into these fairly discrete pages is, of course, an advantage of object-oriented programming: a programmer can make use of class that some other programmer has written, and these two programmers can be working at the same time. Obviously the programmer using the class must first understand exactly what the class does and how it works.

A Java .java file describes amongst other things the *class interface*. This aspect of the file is the important one in this chapter; you will need to be able to examine the `.java` file defining a class and so work out how to make use of the class in your programs. You will normally be able to see all the details of the implementation of the class too, but this is not important if all you need to do is use the class.

It is also possible to use a class if only the `.class` file of the class is available. This can happen when for some reason the programmer who has written the class does not want a programmer using the class to have access to the details of the class's implementation. In this case, of course, the class interface will have to be specified in some accompanying documentation. We will assume here that the `.java` file is available, so we start by seeing how to understand its contents and so extract the class interface.

We saw a simple class defined in Chapter 6, and we defined a slightly more complicated class in the last chapter. Both of these examples defined a simple class to store details of ducks, and included suitable attributes and methods. In general, the basic format of a `.java` file defining a class is:

```
public class <classname> // the name of the class
{
  // definition of attributes
  // definition of methods
}
```

We saw in the last chapter that it is customary, but not compulsory, to define all the attributes of the class before defining the methods that make use of them. Both can be defined to be either *public* or *private*. The distinction is that anything defined as public is available to any program that makes use of the class, while anything defined as private is available only within the class itself. It follows that for the purposes of writing a program that uses a class we will be most interested in the things that are defined as public.

A common practice is to define all attributes as private and all methods as public. This allows for the programmer to control access to the values of the attributes and so allows for a powerful mechanism called *data hiding*. We will keep to this convention in all the programs in this chapter, and indeed in all the programs in this book, and you are recommended to do the same. The advantages of data hiding are explored in more detail in Chapter 13.

So, the public part of the class normally specifies the methods that can be used on instances of the class (objects). It may also specify attributes but this is unlikely and is usually bad programming practice and so best avoided. The specification of a method tells a programmer using the class the name of the method, the type of value it returns (if any), the types of any values that it requires as parameters (if any), and finally provides one or more Java statements that carry out the method's task.

The file itself should be sufficient to explain completely and unambiguously what can be done with the class. Anything that is not totally clear in the `.java` file should always be explained by suitable comments.

## Preparing to use a class

A program that uses a class is said to *call* the methods of the class. It might be called the *calling program* of the methods. The program must be in the same
