will prove to be an interesting use of what we've learned so far. We'll start with the generic function and then observe how it can be used for more than one type of data.

```
void Swap<T>(ref T first, ref T second)
{
    T temp = second;
    second = first;
    first = temp;
}
```

Create a simple generic function in your code that looks like the above. We have a function called Swap<T>, where T can be any sort of data. We use the ref T to indicate that we're making a reference to the data stored in the variable that's being used in the argument list directly, rather than making a copy of it. Then we make a T temp that holds onto the value of second. After that we tell second to take on the value stored at first. Then we tell first to take on the value that was stored locally in temp. Here's what the function looks like when in use.

```
void UseSwap()
{
    int[] ints = new int[]{ 7, 13 };
    foreach (int i in ints)
        Log(i);
    //thing is: 7 type: System.Int32
    //thing is: 13 type: System.Int32
    Swap(ref ints[0], ref ints[1]);
    foreach (int i in ints)
        Log(i);
    //thing is: 13 type: System.Int32
    //thing is: 7 type: System.Int32

    string[] strings = new string[]{ "First", "Second" };
    foreach (string s in strings)
        Log(s);
    //thing is: First type: System.String
    //thing is: Second type: System.String
    Swap(ref strings[0], ref strings[1]);
    foreach (string s in strings)
        Log(s);
    //thing is: Second type: System.String
    //thing is: First type: System.String
}
```

This prints out 7 and 13, followed by 13 and then 7 after the swap has been applied. Then we apply Swap(ref first, ref second); that swaps the values stored in the array. Without making any additional changes to the swap generic function, we're allowed to pass in an array of strings. This sends First and Second followed by Second and First in the Console, as you might expect. To make this more interesting, we'll create our own form of data.