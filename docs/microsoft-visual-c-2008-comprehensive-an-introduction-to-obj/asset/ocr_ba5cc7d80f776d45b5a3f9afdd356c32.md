+   1. The List<T> class resides in the System.Collections.Generic namespace.
+   2. The List<T> class is more difficult to use than an array because you cannot directly access elements using an index.
+   3. The List<T> class contains nearly 40 useful methods, including ones to search and sort the contained list.

The false statement is #2. The List<T> class allows you to use an index to access individual elements, so it operates like an array.

# YOU DO IT

# CREATING AND DEMONSTRATING A GENERIC METHOD

In the following steps, you will create a small generic method and demonstrate that it can work with several different data types as parameters.

# To create and demonstrate a generic method:

+   1. Open a new file in your text editor and type a simple Student class as follows. You will use this class to generate an object to help demonstrate that a generic method can work with both objects and simple data types. This Student class is identical to the one that appeared in Figure 20-4. If you prefer, you can simply copy the class from the file on your Student Disk.

```
public class Student
{
   public int IdNumber {get; set;}
   public string Name {get; set;}
   public Student(int id, string name)
   {
      IdNumber = id;
      Name = name;
   }
   public override string ToString()
   {
      return("Student #" + IdNumber + " " + Name);
   }
}
```

+   2. In the same file, above the Student class, start a demonstration program that will provide information about a variety of objects.

```
using System;
public class InformationDemo
{
   public static void Main()
   {
```