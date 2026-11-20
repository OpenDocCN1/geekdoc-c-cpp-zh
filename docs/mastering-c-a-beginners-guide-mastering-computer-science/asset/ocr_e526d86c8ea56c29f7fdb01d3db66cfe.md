```
myCat.Name = "James";
Console.WriteLine("The name of my
cat is {0} ",
myCat.Name );
} }
```

# Calling Methods of Objects

Calling the methods of a given object is done through the invocation operator () and with the help of the operator. (dot). The operator dot is not obligatory only if the method is called in the body of another method of the same class. Calling a method is performed by its name followed by () or (<parameters>) for the case when we give it some arguments.

Now is the moment to mention that methods of classes have access modifiers private, public, or protected with which the potential to call them could be restricted. For now, it is enough to know that the access modifier public does not introduce any restrictions for calling the method, i.e., makes it publicly available.

# Calling Methods of Objects–Example

We will complement the example we already provided as we call the method SayMiau of the class Cat. Here is the result:

```
class CatManipulating
{
static void Main()
{
Cat myCat = new Cat();
```