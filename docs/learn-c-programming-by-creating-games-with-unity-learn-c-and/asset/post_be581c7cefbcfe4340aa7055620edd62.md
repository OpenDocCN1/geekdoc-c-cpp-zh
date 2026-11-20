

```
{
}
private void calculateDistance()
{
}
}
```

In the code above, we have defined a class, called Bike that includes two member variables speed and color as well as two member methods accelerate and turnRight. Let's look at the script a little closer; you may notice a few things:

The name of the class is preceded by the keywords public in OOP terms, the keyword public is called an access modifier and it defines how (and from where) this class may be accessed and used. In C# there are at least five types of access modifiers, including public (no restricted access), protected (access limited to the containing class or types derived from this class), internal (access is limited to the current assembly), protected internal (we won't be using this access mode in this book), and private (access only from the containing type).

The names of all variables are preceded by their type (i.e., int), and the keyword this means that these integer variables will be accessible throughout our programme or game.

Some of the names of the methods are preceded by the keywords public void (e.g., for the methods accelerate or turnRight); the void keyword means that the method does not return any data back, while the keyword public means that the method will be accessible throughout our programme.

Some of the names of the methods are preceded by the keywords private void for the method calculateDistance; the void keyword means that the method does not return any data back, while the keyword private means that the method will be accessible only from the containing type (i.e.,

## Accessing class members and variables

Once a class has been defined, it's great to be able to access its member variables and methods. In C# (as for other object-oriented programming languages), this can be done using the dot notation.

The dot notation refers to object-oriented programming. Using dots, you can access properties and functions (or methods) related to a particular object. For example gameObject.transform.position gives you access to the position from the transform of the object linked to this script. It is often useful to read it backward; in this case, the dot can be interpreted as accessing a member of. So in our case, gameObject.transform.position can be translated as “the position of the transform of the object”.

Once a class has been defined, objects based on this class can be created. For example, if we were to create a new Bike object, based on the code that we have seen above, the following code could be used.

```
Bike myBike = new Bike();
```

This code will create an object based on the “template”. You may notice the syntax:

```
dataType variable = new dataType()
```

By default, this new object will include all the member variables and methods defined earlier. So it will have a color and a speed, and we should also be able to access its accelerate and turnRight methods. So how can this be done? Let’s look at the next code snippet that shows how we can access these.

```
Bike b = new Bike();
b.accelerate();
```

In the previous code:
The new bike myBike is created.
The speed is then increased after calling the accelerate method. This method can be called using the dot notation because it is public.
Note that to call an object’s method we use the dot notation.

When defining member variables and methods, it is usually good practice to restrict the access to member variables (e.g., private type) and to define public methods with no or less strict restrictions (e.g., public) that provide access to these variables. These methods are often referred to as getters and setters (because you can get or set values from them).

To illustrate this concept, let's look at the following code:

```
public class Bike
{
private float speed;
private int color;

public void accelerate()
{
speed++;
}
public void turnRight()
{
}
private void calculateDistance()
{
}

public void setSpeed(float newSpeed)
{
speed = newSpeed;
}
public float getSpeed()
{
	return (speed)
}
}
```

In the previous code, we have declared two new methods: setSpeed and getSpeed.

For setSpeed, the type is void as this method does not return any information, and its access is set to public so that it can be accessed with no restrictions.

For getSpeed, the type is float as this method returns the speed, which type is float. Its access is set to public so that it can be accessed with no restrictions.

So, we could combine the code created to date in one programme (or new class) as follows in Unity.

```
using UnityEngine;
using System.Collections;
public class TestCode : MonoBehaviour {
public class Bike
{
private float speed;
private int color;
public void accelerate()
{
speed++;
}
public void turnRight()
{
}
private void calculateDistance()
{
}

public void setSpeed(float newSpeed)
{
	speed = newSpeed;
}

public float getSpeed()
{
	return (speed)
}
}

public void Start ()
{
	Bike myBike = new Bike();
	myBike.setSpeed (23.0f);
	print (myBike.getSpeed());
}
}
```

In the previous code, you may notice at least two differences compared to the previous code that we have created:

At the start of the code, the following two lines of code have been added:

```
using UnityEngine;
using System.Collections;
```

The keyword using is called a directive; in this particular case it is used to import what is called a namespace. Put simply, by adding this directive you are effectively importing (or gaining access to) a collection of classes or data types. Each of these namespaces or “libraries” includes useful classes for your programme. For example, the namespace UnityEngine will include classes for Unity development and System.Collections will include classes and interfaces for different collections of objects. By default, whenever you create a new C# script in Unity, these two namespaces (and associated directives) are included.

We have declared our class Bike within another class called TestCode. TestCode is, in this case, the containing class.

```
public class TestCode : MonoBehaviour {
```

Whenever you create a new C# script, the name of the script (for example TestCode) will be used to define the main class within the script; i.e., the class name matches the script name. The syntax: MonoBehaviour means that the class TestCode is derived from the class MonoBehaviour. This is often referred to as inheritance.

## Constructors

As we have seen in the previous section, when a new object is created, it will, by default, include all the member variables and methods. To create this object, we would use the name of the class, followed by () as per the next example.

```
Bike myBike = new Bike();
myBike.accelerate();
```

In fact, it is possible to change some of the properties of the new object created at the time it is initialized. For example, instead of setting the speed and the color of the object as we have done in the previous code, it would be great to be able to set these automatically and pass the parameter accordingly when the object is created. Well, this can be done with what is called a constructor. A constructor literally helps to construct your new object based on parameters (also referred as arguments) and instructions. So, for example, let's say that we would like the color of our bike to be specified when it is created; we could modify the Bike class, as follows, by adding the following method:

```
public Bike (int newColor)
{
color = newColor;
}
```

This is a new constructor (the name of the method is the same as the class), and it takes an integer as a parameter; so after modifying the description of our class (as per the code above), we could then create a new bike object as follows:

```
Bike myBike = new Bike(2);
```

We could even specify a second constructor that would include both the color and the speed as follows:

```
public Bike (int newColor, float newSpeed)
{
color = newColor;
speed = newSpeed;
}
```

You can have different constructors in your class; the constructor used at the initialization stage will be the one that matches the arguments passed.

For example, let's say that we have two constructors for our Bike class.

```
public Bike (int newColor)
{
color = newColor;
}
public Bike (int newColor, float newSpeed)
{
color = newColor;
speed = newSpeed;
}
```

