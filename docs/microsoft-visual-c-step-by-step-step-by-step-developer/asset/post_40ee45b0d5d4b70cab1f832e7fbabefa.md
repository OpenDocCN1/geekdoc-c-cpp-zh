
## The System.IComparable and System.IComparable<T> interfaces

The algorithm for inserting a node into a binary tree requires you to compare the value of the node that you're inserting with nodes already in the tree. If you're using a numeric type, such as int, you can use the <, >, and == operators. However, if you're using some other type, such as Mammal or Circle described in earlier chapters, how do you compare objects?

If you need to create a class that requires you to be able to compare values according to some natural (or possibly unnatural) ordering, you should implement the IComparable interface. This interface contains a method called CompareTo, which takes a single parameter specifying the object to be compared with the current instance and returns an integer that indicates the result of the comparison, as summarized by the following table:

| Value | Meaning |
| --- | --- |
| Less than 0 | The current instance is less than the value of the parameter. |
| 0 | The current instance is equal to the value of the parameter. |
| Greater than 0 | The current instance is greater than the value of the parameter. |

As an example, consider the Circle class described in Chapter 7. Let's look at it again here:

```
class Circle
{
    public Circle(int initialRadius)
    {
        radius = initialRadius;
    }

    public double Area()
    {
        return Math.PI * radius * radius;
    }

    private double radius;
}
```

You can make the Circle class “comparable” by implementing the System.IComparable interface and providing the CompareTo method. In this example, the CompareTo method compares Circle objects based on their areas. A Circle with a larger area is considered to be greater than a circle with a smaller area.

```
class Circle : System.IComparable
{
    ...

    public int CompareTo(object obj)
    {
        Circle cirObj = (Circle)obj; // cast the parameter to its real type
        if (this.Area() == cirObj.Area())
            return 0;
        if (this.Area() > cirObj.Area())
            return 1;
        return -1;
    }
}
```

If you examine the System.IComparable interface, you'll see that its parameter is defined as an object. However, this approach is not type safe. To understand why, consider what happens if you try to pass something that is not a Circle object to the CompareTo method. The System.IComparable interface requires the use of a cast to access the Area method. If the parameter is not a Circle but some other type of object, this cast will fail. However, the System namespace also defines the generic IComparable<T> interface, which contains the following method:

```
int CompareTo(T other);
```

Notice that this method takes a type parameter (T) rather than an object, and therefore it's much safer than the nongeneric version of the interface. The following code shows how you can implement this interface in the Circle class:

```
class Circle : System.IComparable<Circle>
{
    ...

    public int CompareTo(Circle other)
    {
        if (this.Area() == other.Area())
            return 0;
        if (this.Area() > other.Area())
            return 1;
        return -1;
    }
}
```

The parameter for the CompareTo method must match the type specified in the interface IComparable<Circle>. In general, it's preferable to implement the System.IComparable<T> interface rather than the System.IComparable interface. You can also implement both, and many types in .NET do.

## To create the Tree<TItem> class

- 1. Start Microsoft Visual Studio 2022, if it is not already running.
- 2. On the File menu, point to New, and then select Project.
- 3. In the Create a new project dialog, set the Language dropdown list box to C#, the Platform dropdown list box to Windows, and the Project Type dropdown list box to All project types. Select the Class Library template, and then select Next:

![](img/9e8943a8ec32fe260d556824a524bdf0_453_0.png)

- 4. In the Configure your new project dialog, in the Project name box, type BinaryTree. In the Location box, specify \Microsoft Press\VCSBS\Chapter 17 in your Documents folder. Then select Next.
- 5. In the Additional Information dialog, set the framework to .NET 6.0, and then select Create.

Using the Class Library template, you can create assemblies that can be reused by different applications. To use a class in a class library in an application, you must first copy the assembly containing the compiled code for the class library to your computer (if you didn’t create it yourself) and then add a reference to this assembly.

- 6. In Solution Explorer, right-click Class1.cs, select Rename, and change the name of the file to Tree.cs. Allow Visual Studio to change the name of the class as well as the name of the file when you're prompted.
- 7. In the Code and Text Editor window, change the definition of the Tree class to Tree<TItem>, as shown in bold in the following code:

```
public class Tree<TItem>
{
}
```

- 8. In the Code and Text Editor window, modify the definition of the Tree<TItem> class to specify that the type parameter TItem must denote a type that implements the generic IComparable<TItem> interface. The modified definition of the Tree<TItem> class should look like this (the changes are highlighted in bold):

```
public class Tree<TItem> where TItem : IComparable<TItem>
{
}
```

- 9. Add three public automatic properties to the Tree<TItem> class: a TItem property called NodeData and Tree<TItem> properties called LeftTree and RightTree, as shown in the following code example in bold. Note that the LeftTree and RightTree properties are both explicitly declared as nullable types.

```
public class Tree<TItem> where TItem : IComparable<TItem>
{
    public TItem NodeData { get; set; }
    public Tree<TItem>? LeftTree { get; set; }
    public Tree<TItem>? RightTree { get; set; }
}
```

- 10. Add a constructor to the Tree<TItem> class that takes a single TItem parameter called nodeValue. In the constructor, set the NodeData property to nodeValue, and initialize the LeftTree and RightTree properties to null, as shown in bold in the following code:

```
public class Tree<TItem> where TItem : IComparable<TItem>
{
    ...
    public Tree(TItem nodeValue)
    {
        this.NodeData = nodeValue;
        this.LeftTree = null;
        this.RightTree = null;
    }
}
```

> Note The name of the constructor does not include the type parameter; it's called Tree, not Tree<TItem>.

- 11. Add a public method called Insert to the Tree<TItem> class as shown in bold in the code that follows. This method will insert a TItem value into the tree (once you’ve completed it). The method definition should look like this:

```
public class Tree<TItem> where TItem: IComparable<TItem>
{
 ...
 public void Insert(TItem newItem)
 {
 }
}
```

You’ll implement the recursive algorithm described earlier for creating an ordered binary tree. The constructor creates the initial node of the tree, so the Insert method can assume that the tree is not empty. The code that follows is the part of the algorithm that runs after checking whether the tree is empty. It’s reproduced here to help you understand the code you’ll write for the Insert method in the following steps:

```
...
Examine the value of the node, N, of the tree, B
If the value of N is greater than that of the new item, I
Then
 If the left subtree of B is empty
 Then
 Construct a new left subtree of B with the item I as the node, and empty
 left and right subtrees
 Else
 Insert I into the left subtree of B
 End If
...
```

- 12. In the Insert method, add a statement that declares a local variable of type TItem, called currentNodeValue. Initialize this variable to the value of the NodeData property of the tree, as shown in bold in the following example:

```
public void Insert(TItem newItem)
{
 TItem currentNodeValue = this.NodeData;
}
```

- 13. Add the if...else statement shown in bold in the following code to the Insert method after the definition of the currentNodeValue variable. This statement uses the CompareTo method of the IComparable<T> interface to determine whether the value of the current node is greater than that of the new item:

```
public void Insert(TItem newItem)
{
 TItem currentNodeValue = this.NodeData;
 if (currentNodeValue.CompareTo(newItem) > 0)
 {
 // Insert the new item into the left subtree
 }
 else
{
```
