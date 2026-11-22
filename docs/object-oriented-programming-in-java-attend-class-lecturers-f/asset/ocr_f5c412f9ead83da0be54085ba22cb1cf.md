![](bbox=[0.063, 0.031, 0.502, 0.133])

# Dynamic Method Dispatch:

This is an extremely important concept in Java. Java can implement runtime polymorphism through this technique. This technique is considered to implement runtime polymorphism because the call to an overridden method is resolved dynamically at runtime. Java will call the appropriate method based on the object which we are referring.

```
package javaclassnotes.programs;
class MyParentClass
{
public void showMe()
{
System.out.println("I am in Parent class");
}
}
class MyChildClass extends MyParentClass
{
public void showMe()
{
System.out.println("I am in Child class");
}
}
class DynamicMethodDispatchEx
{
public static void main(String args[])
{
System.out.println("****Dynamic Method Dispatch Demo****");
MyParentClass parent=new MyParentClass();
parent.showMe();
MyChildClass childOb=new MyChildClass();
/*Parent class reference to a child object*/
parent=childOb;
```