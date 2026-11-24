+   a. If the value of the position member is -1, call the local IndexTree method. Pass 0 as the parameter to the IndexTree method.

+   b. If the value of the position member is greater than the value of the index variable, call the GetItemAtIndex method of the LeftTree property and return the value that is generated. Pass the value of the index parameter to the GetItemAtIndex method.

+   c. If the value of the position member is less than the value of the index variable, call the GetItemAtIndex method of the RightTree property and return the value that is generated. Pass the value of the index parameter to the GetItemAtIndex method.

+   d. At the end of the method, return a reference to the current object.

Your code should resemble the following code example.

```
private Tree<TItem> GetItemAtIndex(int index)
{
    // Add the index values if they're not already there
    // (this.position == -1)
    if {
        this.IndexTree(0);
    }

    if (this.position > index)
    {
        return this.LeftTree.GetItemAtIndex(index);
    }

    if (this.position < index)
    {
        return this.RightTree.GetItemAtIndex(index);
    }
    return this;
}
```

10. After the GetItemAtIndex method, add a private method named GetCount. This method should accept an integer parameter named accumulator, and return an integer value. Add code to the method to perform the following actions:

+   a. If the LeftTree property is not null, call the GetCount method of the LeftTree property and store the result in the accumulator variable. Pass the current value of the accumulator variable to the GetCount method.

+   b. Increment the value in the accumulator variable.