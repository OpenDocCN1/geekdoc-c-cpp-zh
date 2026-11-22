```
//declaring an interface
public interface Predator
{
    //interface body
    // declaring abstract methods
    void catchPrey();
    void eatPrey();
}
```

As it is not essential to specify the public and abstract keywords while declaring the methods in an interface; therefore, methods in the preceding code snippet are declared without using these keywords.

Let's learn how to implement interfaces in the next section.

# Implementing Interfaces

A class can implement an interface by using the implements keyword. If a class implements more than one interface, then they must be separated by a comma. Interface methods are implicitly public so that they can be implemented outside the interface. A class can partially implement an interface if it is an abstract class. Listing 8 shows the IntImpl.java file in which an interface is declared, which is implemented by a class (you can find the IntImpl.java file on the CD in the code/chapter 5 folder).

# Listing 8: Implementing an Interface

```
interface Demo
{
    public void push(Object item);
    object pop();
}
public class IntImpl implements Demo
{
    object [] stArray;
    int tos;
    IntImpl(int capacity)
    {
        stArray = new Object[capacity];
        tos = -1;
    }
    public void push(Object item)
    {
        stArray[++tos] = item;
    }
    public object pop()
    {
        object ob = stArray[tos];
        tos--;
        return ob;
    }
    public static void main(String s[])
    {
        IntImpl obj = new IntImpl(3);
        obj.push("Mohan");
        obj.push("Nanak");
        System.out.println(obj.pop());
    }
}
```