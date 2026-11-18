```
catch (IOException ioe) {
    System.err.println ("Error reading from " + filename);
    ioe.printStackTrace ();
}
```

# Inheritance

It is not uncommon for an application to contain many classes that are very similar. Applications will deal with different types of people, bank accounts, books, or animals. There are many occasions when a method written for one class can be used in another and where different classes have the same attributes. In this case there can often be a great deal of code that has to be duplicated in the different classes. We have seen several times when code for different types of animal has had to be duplicated in different classes.

Sometimes the classes form a hierarchy. For example, if an application needs classes representing different kinds of people – students, teachers, bus conductors – many of the different classes will have the same attributes. It would be very wasteful to have to implement the same methods in each class. Inheritance Java provides a mechanism to allow for this, called inheritance. Inheritance allows the programmer to define one class and to allow other classes to inherit attributes and methods of this class. The allowed classes have all the attributes and methods of this class and can also have their own. The most common example is probably a class for People that would hold names, birthdays, and so on, and would be inherited by classes representing particular types of people such as students and bus conductors.

The class that contains the common attributes and methods is called the base class and the classes inheriting from it are called derived classes. The base class is defined first in the usual way:

```
public class Person {
private String name;
private int age;
private String address;

public Person ()
{
}

public void setName (String newName)
{
name = newName;
return;
}

public void setAge (int newAge)
{
age = newAge;
return;
}

public void setAddress (string newAddress)
{
address = newAddress;
return;
}
```