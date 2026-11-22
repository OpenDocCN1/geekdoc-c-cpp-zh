```
return (x);
}

static void Main(string[] args)
{
    Environment.CurrentDirectory =
        Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
    string serFile = "ser01.bin";
    // The file into which we will store the data on the desktop.
    Circle circle01 = new Circle(12.53F);
    Console.WriteLine("this type is {0}", circle01.GetType().Name);
    Console.WriteLine("radius = {0}", circle01.GetRadius());
    Console.WriteLine("Area = {0}", circle01.area);
    Console.WriteLine("Diameter = {0}", circle01.GetRadius(), circle01.diameter);
    Console.WriteLine("Circumference = {0}", circle01.GetRadius(), circle01.circumference);
    Console.WriteLine("Now going to serialize");
    Serialize(circle01, serFile);

    Console.WriteLine("Now going to deserialize");
    Circle circle02 = DeSerializeCircle(serFile);
    // We've deserialized circle01 into circle02. Let's look at the values of circle01 to
    // indeed prove that we deserialized properly.
    Console.WriteLine("this type is {0}", circle02.GetType().Name);
    Console.WriteLine("radius = {0}", circle02.GetRadius());
    Console.WriteLine("Area = {0}", circle02.area);
    Console.WriteLine("Diameter = {0}", circle02.GetRadius(), circle01.diameter);
    Console.WriteLine("Circumference = {0}", circle01.GetRadius(), circle01.circumference);
    Console.ReadKey();
}
}
```

10. We have the following Circle objects which have been put into a List<Circle> as follows:
Circle circle_01 = new Circle(2.5F); Circle circle_02 = new Circle(3.5F);
Circle circle_03 = new Circle(12F); Circle circle_04 = new Circle(25F);
List<Circle> circleList01 = new List<Circle>();
circleList01.Add(circle_01); circleList01.Add(circle_02); circleList01.Add(circle_03);
circleList01.Add(circle_04);
Write a program which serializes and then deserializes this List<Circle>, printing out the radius of each of the Circle objects in the deserialized list.
Add the following methods to the preceding exercise:

```
public static void SerializeCircleList(List<Circle> x, string serList)
{
    // -- Serialization method --
    BinaryFormatter formatter = new BinaryFormatter();
    Stream stream = new FileStream(serList, FileMode.Create, FileAccess.Write, FileShare.None);
    formatter.Serialize(stream, x);
    stream.Close();
}

public static List<Circle> DeSerializeCircleList(string serList)
{
    // -- Deserialization method --
    BinaryFormatter formatter = new BinaryFormatter();
    Stream stream = new FileStream(serList, FileMode.Open, FileAccess.Read, FileShare.Read);
    List<Circle> x = (List<Circle>)formatter.Deserialize(stream);
    stream.Close();
    return (x);
}
```