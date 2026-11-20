
- when the screen is refreshed (e.g., every frame).
- when a collision occurs between the player and another object.
- when the game starts (i.e., once).

## Polymorphism (general concepts)

The word polymorphism takes its meaning from poly (several) and morph (shape); so it literally means several forms. In object-oriented programming, it refers to the ability to process objects differently (or more specifically) depending on their data type or class. Let’s take the example of adding. If we want to add two numbers, we will make an algebraic addition (e.g., 1 + 2). However, adding two string variables may mean concatenating them (adding them one after the other). For example, adding the text “Hello” and the text “World” would result in the text As you can see, the way an operation is performed on different data types may vary and produce different results. So again, with polymorphism we will be able to customize methods (or operations) so that data is processed based on its type of class. So, let’s look at the following code which illustrates how this can be done in C#.

```
public class AddObjects
{

public int add (int a, int b)
{
return (a + b);
}

public string add (string a, string b)
{
return (a + b);
}
}
```

In the previous code, it is possible to add two different types of data: integers and strings. Depending on whether two integers or two strings are passed as parameters, we will be calling either the first add method or the second add method.

## Dynamic polymorphism

In C#, dynamic polymorphism can be achieved using both abstract classes and virtual functions.

In C#, it is possible to create a class that will provide a partial implementation of an interface. Broadly, an interface defines what a class should include (i.e., member methods, member variables or events), but it does not declare how these should be implemented. So, an abstract class will include abstract methods or variables; which means that this class will define the name and type of the variables, the name of the methods, as well as the type of data returned by this method. It is called abstract because you cannot implement this type of class (it can never be “materialized”); however, it can be used as a template (or “dream” class) for derived classes. Let’s look at the following example.

### abstract class Vehicle

```
{
public abstract void decelerate();
}
class Bike : Vehicle
{
private float speed;
private int color;
public Bike(float newSpeed)
{
speed = newSpeed;
}
public override void decelerate()
{
speed--;
}
}
```

In the previous code:

We declare an abstract class
We declare an abstract method called decelerate
We then create a new class called Bike inherited from the abstract class Vehicle,
but with its own constructor.
We then override the abstract method decelerate to use our own
implementation.

Using an abstract class just means that we list methods that would be
useful for the children; however, the children will have to define how the
method should be implemented.

The second way to implement dynamic polymorphism is by using
virtual methods or variables. In the case of virtual we declare a method
that will be used by default by objects of this class or inherited classes;
however, in this case, even if the method is ready to be used (i.e., because
we have defined how it should be implemented), it can be changed (or
overridden) by the child (i.e., the inherited class) to fit a specific purpose.
In this case (i.e., inherited method), we need to specify that we override
this method using the keyword

The key difference between an abstract and a virtual method is that,
while an abstract method should be overridden, a virtual methods may be
overridden if the base method (i.e., the method declared in the base class)
does not suit a particular purpose.

Let's look at an example:

```
class Vehicle
{
protected float speed;
public virtual void accelerate()
{
speed += 10;
}
public Vehicle(float newSpeed)
{
speed = newSpeed;
}
}
class Bike : Vehicle
{
public override void accelerate()
{
speed++;
}
public Bike(float newSpeed) : base(newSpeed){}
}
```

In the previous code:

We declare a class
It includes both a protected variable speed and a virtual method called accelerate
This method is virtual, which means that inherited classes will be able to
modify (override) it, if need be.

The class Bike has its own constructor; however, this constructor inherits
from the parent's constructor; this means that by calling the constructor of
the class Bike, we effectively call the parent's (of the base's) constructor,
using the syntax:

```
public Bike(float newSpeed) : base(newSpeed){}
```

We then create a new class Bike that inherits from the class Vehicle. In this class, we override the method accelerate using the keyword override so that the speed is just incremented by one.

## NameSpaces

When you create a new script in Unity, it usually includes the following lines at the top of the script automatically.

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
```

This code is effectively specifying the location of some classes that you may use in your code, and provides information about what namespace (which is comparable to a folder or directory) a specific class belongs to. This is to avoid any clash or confusion and to ensure that even if a class is declared in two different namespaces, that it is clear as to which class (and namespace) you want to use.

So what is a name space?

Namespaces are containers within which you can declare classes; let’s look at the following example:

```
namespace NameSpace1
{
public class MyClass
{
public static int add(int a, int b)
{
return (a + b);
}
}
}
namespace NameSpace2
{
public class MyClass
{
public static int add(int a, int b, int c)
{
return (a + b + c);
}
}
}
```

In the previous code:

We declare two namespaces called NameSpace1 and NameSpace2
Within these namespaces, that act as containers, we declare a class called MyClass
So we have two classes with the exact same name (i.e., MyClass), however, we can
manage to tell them apart based on their namespace (or their container).

Now that the two different namespaces have been defined, we need to find
a way to specify which namespace will be used when classes with the
same name are used or instantiated.

This can be done in at least two ways. The first way is to implicitly
mention the namespace and the nested class within. For example, we
could write the following code to refer to the first class, as illustrated in
the next code snippet.

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
public class MyNameSpacesExample : MonoBehaviour
{
void Start ()
{
int sum1 = NameSpace1.MyClass.add(1,2);
int sum2 = NameSpace2.MyClass.add(1,2,3);
print ("Sum1:" + sum1 + "; Sum2:" + sum2);
}
}
```

In the previous code:

We access the method that is both public and static, from the class
MyClass that is within the namespace NameSpace1
We also access the method add (that is both public and static) from the
class MyClass that is within the namespace NameSpace2
The add method that is used in the previous example is public so it can be
accessed from anywhere in our programme; it is also static so it can be
accessed without the need to instantiate an object of the class

Another way to do this is to specify, from the very start of the script,
that we will be using the namespaces NameSpace1 or NameSpace2 and this can be done
with the keyword called using as follows:

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using NameSpace1;
public class MyNameSpacesExample : MonoBehaviour
{
void Start ()
{
int sum1 = MyClass.add(1,2);
print ("Sum1:" + sum1);
}
}
```

In the previous code:

We declare (or we make a reference to) the namespace NameSpace1
This means that, if in doubt about where to find a particular class, it may
be found in this namespace.
We then call the method add however, because we have defined a reference to
the namespace the system will automatically look into this namespace to
find the class MyClass and the method add

So how can namespaces be used in Unity?
Using namespaces in Unity can make your code more concise and it
can also save you a lot of time. For example, let's say that you want to
write some text onscreen through UI objects (such as UI Text objects)
from your script. In this case, you may use code that is similar to the
following:

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
public class NameSpaceForUI : MonoBehaviour
{
// Use this for initialization
void Start () {
GameObject.Find ("TextUI").GetComponent ().text = "";
GameObject.Find ("scoreUI").GetComponent ().text = "Score:";
}
}
```

In the previous code, we declare that we will be using the UI
namespace with the code:
