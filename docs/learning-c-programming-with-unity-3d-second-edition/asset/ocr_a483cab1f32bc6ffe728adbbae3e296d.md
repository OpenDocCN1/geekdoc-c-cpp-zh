```
class DataFields
{
    public int myNumber;

    public void PrintMyNumber()
    {
        Debug.Log(myNumber);
    }
}
```

A function to print with Debug.Log(myNumber); added into the PrintMyNumber() function, is made public in the same way as myNumber. We’ll get a better look at functions in Chapter 5, but this example serves as a quick and dirty introduction come back to a simple function nonetheless.

The PrintMyNumber function and the myNumber field both live together in the DataFields class and share the same scope. The dot operator is only necessary to access members inside of an object. The members of DataFields are next to one another inside of the class.

```
DataFields firstData = new DataFields();
firstData.myNumber = 3;
firstData.PrintMyNumber();
// 3
```

The instance of firstData, in the example above contains the myNumber and PrintMyNumber() members. To access the members inside of firstData you do need the dot operator. The dot operator allows you to use the specific member of a specific object. Each instance of the object is unique. This allows you to specify what happens to each unique instance of a DataFields object.

# 4.4.4 Class Scope

Members of a class may appear in any order within the class definition. The arrangement of data and function depends on style and practice. One practice might be to keep data fields next to the functions that use them.

```
class DataFunctionPairGrouping
{
    public int MyCounter;
    public void UseMyCounter()
    {
        MyCounter += 1;
        Debug.Log(MyCounter);
    }

    public float MyFloat;
    public void UseMyFloat()
    {
        MyFloat += 1.0f;
        Debug.Log(MyFloat);
    }
}
```