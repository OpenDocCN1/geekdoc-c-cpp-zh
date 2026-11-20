It's important to note that the IEnumerator intEnumerator is an object. To use it for something else, we'll need to cast it to whatever it is we're expecting. We will need to remember this later on. We can use the IEnumerator o outside of a while loop.

```
void UseWithoutLoop()
{
    IEnumerator intEnumerator = intArray.GetEnumerator();

    intEnumerator.MoveNext();
    Debug.Log("Current int: " + intEnumerator.Current);
    // Current int: 10

    intEnumerator.MoveNext();
    Debug.Log("Current int: " + intEnumerator.Current);
    // Current int: 20

    intEnumerator.MoveNext();
    Debug.Log("Current int: " + intEnumerator.Current);
    // Current int: 30

    intEnumerator.MoveNext();
    Debug.Log("Current int: " + intEnumerator.Current);
    // Current int: 40
}
```

This might not be the most efficient way to use an IEnumerator, but this is a good approximation of what's happening inside of the while loop. The intEnumerator.MoveNext(); function call tells intEnumerator to change the value of intEnumerator.Current. To make this more clear, we'll add in why the while loop works.

```
void UseIfIterator()
{
    int[] someInts = new int[] { 1, 3, 7 };
    IEnumerator intEnumerator = someInts.GetEnumerator();
    if (intEnumerator.MoveNext())
    {
        Debug.Log("Current int: " + intEnumerator.Current);
    }
    if (intEnumerator.MoveNext())
    {
        Debug.Log("Current int: " + intEnumerator.Current);
    }
    if (intEnumerator.MoveNext())
    {
        Debug.Log("Current int: " + intEnumerator.Current);
    }
    if (intEnumerator.MoveNext())
    {
        Debug.Log("I won't get called.");
    }
}
```