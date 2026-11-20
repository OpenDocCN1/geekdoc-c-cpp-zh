```
int[] primes = { 1, 3, 5, 7, 11, 13, 17, 23, 27, 31 };
int[] fibonacci = { 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144 };
int[] powersOfTwo = { 1, 2, 4, 8, 16, 32, 64, 128, 255, 512, 1024 };
```

Of course, these aren't complete sets of numbers, but that's not the point. They are different lengths, and we don't need to keep track of how many items are stored in each array to print out their contents.

```
int[] primes = { 1, 3, 5, 7, 11, 13, 17, 23, 27, 31 };
int[] fibonacci = { 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144 };
int[] powersOfTwo = { 0, 1, 2, 4, 8, 16, 32, 64, 128, 255, 512, 1024 };
ArrayList numbers = new ArrayList(primes, fibonacci, powersOfTwo);
int numArrays = numbers.Count; /* ArrayList uses .Count, not .Length */
for (int i = 0; i < numArrays; i++)
{
    int[] nums = numbers[i] as int[];
    int items = nums.Length;
    for (int j = 0; j < items; j++)
    {
        Debug.Log(nums[j]);
    }
}
```

In the above code fragment, we've added in three different arrays of integers. After that we declare a new ArrayList called numbers fulfilled with a new ArrayList { primes, fibonacci, powersOfTwo }. This fills the new ArrayList with the three different int[] arrays, where each int[] has a different Length property.

ArrayLists differ from a regular array in that its Length property is called Count. Therefore, to get the number of items stored in the ArrayList, we use numbers.Count rather than Length. This is assigned to an int numArrays for use in a loop.

To learn about the difference, we could post on a forum, “How do I get the size of an ArrayList?” Alternatively, we could right click on the ArrayList type and select Go To Definition F12 from the following pop-up:

![](bbox=[0.105, 0.605, 0.65, 0.775])

This brings us to the declaration of classes and all of the things that the ArrayList allows us to do. Scroll through the options till we find something we can use.

```
public virtual int Count
{
    get;
}
```