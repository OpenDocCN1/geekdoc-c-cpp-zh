your programme. For example, the namespace UnityEngine will include classes for Unity development and System.Collections will include classes and interfaces for different collections of objects. By default, whenever you create a new C# script in Unity, these two namespaces (and associated directives) are included.

We have declared our class Bike within another class called TestCode is, in this case, the containing class.

```
public class TestCode : MonoBehaviour {
```

Whenever you create a new C# script, the name of the script (for example TestCode will be used to define the main class within the script; i.e., The syntax: Monobehavior means that the class TestCode is derived from the class This is often referred to as inheritance.

# Constructors

As we have seen in the previous section, when a new object is created, it will, by default, include all the member variables and methods. To create this object, we would use the name of the class, followed by as per the next example.

```
Bike myBike = new Bike();
myBike.accelerate();
```

In fact, it is possible to change some of the properties of the new object created at the time it is initialized. For example, instead of setting the speed and the color of the object as we have done in the previous code, it would be great to be able to set these automatically and pass the parameter accordingly when the object is created. Well, this can be done with what is called a A constructor literally helps to construct your new object based on parameters (also referred as arguments) and instructions. So, for example, let's say that we would like the color of our bike to be specified when it is