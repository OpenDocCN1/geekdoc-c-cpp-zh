the fields contained in the subClassA type. If we Debug.Log() the field.Name, we simply get firstInt, secondInt, and thirdInt printed to the Console.

By itself we now know that there are three fields, and we know their names. We can expand the Debug.Log() to the following and get more information:

```
Debug.Log(field.Attributes + " " + field.FieldType + " " + field.Name);
```

The above code gives us a pretty good view of the different fields in the subClassA's variables.

```
Public, Static System.Int32 firstInt
Public System.String secondInt
Public System.Int32 thirdInt
```

The above code is a slightly edited version of the output from the Console showing us that the firstInt is public and static; it's an Int32. From this we're able to do a few tasks, like making decisions based on the attribute and type. This sort of information can be used for many different tasks.

From the information extracted from FieldInfo[] fields, we're able to understand what we can do to each variable inside of subClassA. Even with deceptively named variables like string secondInt;, we can tell that it's not actually storing an int value.

# 8.7.2 Reflection MethodInfo

Aside from the fields found in a class, it's also possible to find functions. Because each class may or may not have a function of the same name, it's possible to sort through a number of classes and find functions in each one.

By starting with a few different subclasses, we can observe a very short list of different classes.

```
class subClassA
{
    public static int firstInt;
    public string secondInt;
    public thirdInt;
    public subClassA(int first, int second, int third)
    {
        firstInt = first;
        this.secondInt = second.ToString();
        this.thirdInt = third;
    }

    public void OnUpdate ()
    {
        Debug.Log("subClassA Updating A");
    }
}
class subClassB
{
    public void OnUpdate ()
    {
        Debug.Log("subClassB Updating B");
    }
}
class subClassC
{
    public void NotUpdate ()
    {
    }
}
```