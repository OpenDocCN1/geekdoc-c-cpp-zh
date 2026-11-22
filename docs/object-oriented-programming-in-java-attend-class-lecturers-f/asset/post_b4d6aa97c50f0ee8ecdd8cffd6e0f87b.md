
![](img/6ec362c19fdbeea7adcd81233ec12ee4_64_0.png)

- 2. Supply the required information and click finish.

![](img/6ec362c19fdbeea7adcd81233ec12ee4_64_1.png)

- 3. Now you'll see the package in your package explorer view e.g. it may look like as below:

```
JavaClassNotes
javaclassnotes
assignments
programs
testprograms
```

> [Note: here in this package, already there are some packages and classes-which we made earlier.]

- 4. Now Right click the package name->new->Class/Package etc to put classes/sub packages etc. inside the created package. It may have the following structure:

## Implementation:

Now let us go through an example. Consider two travel companies-a and b. Company a conducts tours for Goa and Kerala. Company b conducts tours for Goa and Andaman. Any tourist can seek information from them for any particular tour package.

Here we have covered both of the following scenarios:

- 1. Less challenging situation:

Only Company a conducts tour for Kerala and Only company b conducts tour for Andaman.

- 2. More Challenging situation:

Notice that both of the companies are providing tour for Goa. And we need to get the information through the GoaPackage Class. [See both the packages are using the same class name]

## Eclipse Package Explorer View:

```
tour.company
a
GoaPackage.java
KeralaPackage.java
b
AndamanPackage.java
GoaPackage.java
```

```java
// GoaPackage.java [For Company A, in tour.company.a package]
package tour.company.a;
public class GoaPackage
{
int basic_price=10000;
public void ShowPrice()
{
System.out.println("***Tariff for Goa tour in Company A***" );
System.out.println("For two person , Goa tour package is Rs. "+ basic_price*2);
System.out.println("For four person , Goa tour package is Rs. "+ basic_price*4 );
    System.out.println("******************");
}
}
```

```java
// KeralaPackage.java [For Company A, in tour.company.a package]
package tour.company.a;

public class KeralaPackage
{
int basic_price=7000;
public void ShowPrice()
{
    System.out.println("***Tariff for Kerala tour in Company A***");
    System.out.println("For two person , Kerala tour package is Rs. "+ basic_price*2 );
    System.out.println("For four person , Kerala tour package is Rs. "+ basic_price*4 );
    System.out.println("******************");
}
}
```

```java
// AndamanPackage.java [For Company B, in tour.company.b package]
package tour.company.b;

public class AndamanPackage
{
int basic_price=12000;
public void ShowTariff()
{
    System.out.println("***Tariff for Andaman tour in Company B***");
    System.out.println("For two person , Andaman tour package is Rs. "+ basic_price*2 );
    System.out.println("For four person , Andaman tour package is Rs. "+ basic_price*4 );
    System.out.println("**********");
}
}
```

```java
// GoaPackage.java [For Company B, in tour.company.b package]
package tour.company.b;
public class GoaPackage
{
int basic_price=15000;
int serviceTax=2000;
public void ShowTariff()
{
int forTwoPerson=basic_price*2 +serviceTax;
int forFourPerson=basic_price*4 +serviceTax;
System.out.println("***Tariff for Goa tour in Company B***");
System.out.println("In Company A:For two person , Goa tour package is Rs. "+ forTwoPerson);
System.out.println("In Company A:For four person , Goa tour package is Rs. "+ forFourPerson );
System.out.println("**************************");
}
}
```

```java
//Our main
package javaclassnotes.programs;
/*
import tour.company.a.KeralaPackage;
import tour.company.a.GoaPackage;
//or, simply use the following statement*/
import tour.company.a.*;
 //For company B packages
import tour.company.b.*;

public class PackageEx {
public static void main(String args[])
{
System.out.println("****Package Example Demo****");
// Only CompanyA has KeralaPackage
KeralaPackage keralaPackageInA=new KeralaPackage();
keralaPackageInA.ShowPrice();
//Only CompanyB has AndamanPackage
AndamanPackage companyBAndamanPackage=new AndamanPackage();
companyBAndamanPackage.ShowTariff();
//Company A and B both have package for //Goa.
tour.company.a.GoaPackage companyAGoaPackage=new tour.company.a.GoaPackage();
//GoaPackage companyAGoaPackage=new //GoaPackage();
companyAGoaPackage.ShowPrice();
tour.company.b.GoaPackage companyBGoaPackage=new tour.company.b.GoaPackage();
companyBGoaPackage.ShowTariff();
}
}
```

## Output:

![](img/6ec362c19fdbeea7adcd81233ec12ee4_68_0.png)

## Note:

- 1. Remember that in Java, all classes in java.lang package, are imported by default.
- 2. You must remember the visibility control mechanism with the following table:

| | public | protected | private | Default/No modifier |
|---|---|---|---|---|
| Same class | Yes | Yes | Yes | Yes |
| Subclass in same package | Yes | Yes | No | Yes |
| Non-subclass in same package | Yes | Yes | No | Yes |
| Subclass in different package | Yes | Yes | No | No |
| Non-subclass in different package | Yes | No | No | No |

## OOPs Concepts Revisited

The fundamental features of object oriented programming is as below:

- 1. Class and Object
- 2. Polymorphism
- 3. Abstraction
- 4. Encapsulation
- 5. Inheritance
- 6. Message passing
- 7. Dynamic binding.

Teacher asks:

**Can you tell me how we have covered these in Java?**

- 1. Class and Object-Almost in every example, we have used classes and objects.
- 2. Polymorphism-Method overloading and overriding.
- 3. Abstraction-Abstract classes and Interfaces.
- 4. Encapsulation-Each class can be an example. A more effective example can be a class with a private member and getter-setter.
- 5. Inheritance-Examples in inheritance.
- 6. Message passing- Mostly observed in a multithreaded environment. But also the dynamic method dispatch example can be treated in this category.
- 7. Dynamic binding –Through the example in the dynamic method dispatch (method overriding).

Students ask:

**What are the different types of polymorphism?**

- 1. Compile time polymorphism-Which method needs to call is resolved by the compiler. So, it is also known as early binding. Since the call is resolved early, it is faster in general.
- 2. Run time polymorphism (Or, Dynamic Polymorphism) –Which method needs to call will be decided during runtime. That is why, it is also known as late binding and it is slower compared to early binding.

Students ask:

## Does Java support pointers like C/C++?

No. One of the main reason is we can access beyond our intended data boundary which is really dangerous. Apart from this, if we support pointers, memory management will become tedious, because, in many cases, they are error-prone. We believe, as long as we are in the Java execution environment, we'll never feel the need of using a pointer.

## Use of static keyword

Sometimes we need variables that can be used without creating any object of that class. To serve that purpose, we tag the member/s with the keyword static. When a member is preceded with the keyword static, the member can be accessed before any object of that class is created i.e. we do not need to reference any object in this context.

Consider the below example:

Implementation-1:

```java
package javaclassnotes.programs;

class StaticDemo1
{
//static members
static int myStaticInt=5;
static String myStaticString="I am a static string";
//Non static members
int myNonStaticInt=25;
}

public class StaticEx1
{
public static void main(String args[])
{
    System.out.println("***Use of static variables***");
//We can call static members with the class name itself
//No need to create objects
System.out.println("myStaticInt value is : "+StaticDemo1.myStaticInt);
System.out.println("myStaticString value is : "+StaticDemo1.myStaticString);
//Error:We cannot call instance variable with class name.
//System.out.println("myNonStaticInt value is : "+StaticDemo1.myNonStaticInt);
}
}
```
