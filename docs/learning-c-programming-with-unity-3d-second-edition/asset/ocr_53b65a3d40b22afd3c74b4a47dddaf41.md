After shortening the array of ints to only three items, we'll see what happens if we use if intEnumerator.MoveNext() past the length of the array. Does intEnumerator.Current have a value? The array is three items long, so the fourth if statement returns false, and a fourth Current value won't be printed. The IEnumerator function of an array returns a useful little trick to use for tasks involving arrays.

# 7.13.1.2 What Doesn't Work

For many of the basic tasks involving arrays, you might use the foreach statement. The following code fragment could work on its own if you didn't use a foreach statement.

```
void UseStringArray()
{
    string[] strings = new string[] { "A", "B", "C" };
    IEnumerator strEnumerator = strings.GetEnumerator();
    foreach (string s in strEnumerator)
    {
        Debug.Log(s);
    }
}
```

With a foreach statement, we might expect the IEstring to contain something useful as though it were a simple array. However, this is not the case. The IEstring type doesn't actually give access to its contents without providing it though Current. Just as interestingly, if you were to ask for IEString.Current, the first value found has nothing in it.

```
string[] strings = new string[] { "A", "B", "C" };
IEstring strEnumerator = strings.GetEnumerator();
Debug.Log(strEnumerator.Current);
```

Try doing the above code sample and you'll get a run-time error message:

![](bbox=[0.1, 0.62, 0.9, 0.66])

The enumeration process has not started, it seems. This requires at least one use of MoveNext() before the IEstring variable's current object has a value of some kind. As we've seen, there are various ways to use MoveNext() to get a value from the Current property in the IEstringable data type.

Take a moment to think about what's going on. The IEstring is an interface class written by C# programmers. It was created to provide you, the programmer, a method to make a consistent interface that can be incorporated into your code smoothly. Once implemented, other programmers can use your class as they would use any other IEstring. You can think of it as adding a handy feature to your class. However, to fully implement the feature and make sure that it does what you want it to, you'll need to understand how it's expected to work.

# 7.13.2 Implementing IEstring

The implementation of an enumerator comes in two new additions to your starting class. This means you can take any existing class and add an enumerator to it. So you could take any zombie, and make an array of that zombie enumerable. In this example we'll look at AZombie class which is simply a wrapper for a zombie's name.