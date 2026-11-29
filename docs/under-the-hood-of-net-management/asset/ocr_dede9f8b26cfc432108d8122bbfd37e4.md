```
private void EnsureCapacity(int min)
{
    if (this._items.Length < min)
    {
        int num = (this._items.Length == 0) ? 4
            : (this._items.Length * 2);
        if (num < min)
        {
            num = min;
        }
        this.Capacity = num;
    }
}
```

Listing 4.56: The EnsureCapacity method means that memory doubles when more is needed.

This method means that if there are no elements in the array, it will initialize it to 4 elements. If there are elements in the array but more are needed, we will double the size of the array. Of course, as a user of the List<T>, you are completely oblivious to this doubling, because the resizing logic happens in the Capacity property, which has two significant implications. Firstly, if we do not properly initialize our List, we will need to perform several resizing operations as the size grows. This means that, when you have a small list, you will spend more time resizing arrays than anything else. The second implication is that, with large arrays, we may actually have twice as much memory allocated as we would expect. As soon as you hit one of the power of 2 boundaries, the memory allocated will be doubled, which will cause your program to use more memory than you would expect.

It is important to not accept the default constructor for List and its variations. Instead, use the overloaded constructor where you can specify the initial capacity. This will reduce the number of initial resizing operations that are needed. If you pick the initial size well, you may be able to entirely eliminate the need for resizing operations. Just be careful, because if you guess too low, then as soon as you exceed your estimate the memory requirements of your code will double.