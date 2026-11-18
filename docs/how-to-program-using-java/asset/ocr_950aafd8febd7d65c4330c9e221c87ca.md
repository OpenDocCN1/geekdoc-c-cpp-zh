So far we have the definitions of the methods; the implementations themselves will need to be added later. For the moment the class looks like this:

```
public class Duck
{
  // Attributes
  private String name;
  private int age, x, y;
  private double value;

  // Methods
  public int getAge ()
  {
    // implementation here
  }

  public void printNeatly ()
  {
    // implementation here
  }

  public double distanceFrom (int someX, someY)
  {
    // implementation here
  }

}
```

Remember that while the Java is correct in this example this is not a complete definition of the class. The implementations of the methods are still missing but, before adding these, there is one more method to include.

# The constructor

There is one last method to add. We have seen that to declare an object the programmer specifies the type of the object to be declared, provides an identifier, and calls the constructor.

```
<class name> <identifier> = new <constructor>();
```

The constructor is the special method that takes care of creating an instance of the class, an object. The name of the class and the constructor are, obviously, the same. If the constructor has been defined to take parameters these are also provided in the brackets. The name of the constructor should be written in exactly the same as the name of the class given at the top of the file; this includes the case of the letters. Any mistake will mean that the method is not recognised as the constructor.

Happily what the constructor needs to do is taken care of automatically. All of the memory happens behind the scenes and the programmer does not need to worry about it. The constructor may also assign default values for some of the attributes; comments should be added to the header file to document this (and explain the values that are used) if this is the case. It is very poor if the implementation of the constructor (or any other method for that matter) has to be examined to determine exactly what it does.