This statement creates a `List` object, referenced by the `nameList` variable. Notice that in this example the word `string` is written inside angled brackets <> immediately after the word `List`. This specifies that the `List` can hold objects of the `string` data type. If you try to store any other type of object in this `List`, an error occurs.

Here is an example of how you create a `List` object that can be used to hold integers:

```
List<int> numberList = new List<int>();
```

This statement creates a `List` object, referenced by the `numberList` variable. Notice that in this example the word `int` is written inside angled brackets <> immediately after the word `List`.

# Initializing a List

You can optionally initialize a `List` object when you declare it. Here is an example:

```
List<int> numberList = new List<int>() { 1, 2, 3 };
```

This statement creates a `List` object that can hold integers and initializes it with the values 1, 2, and 3. Here is an example that creates a `List` object to hold strings and initializes it with three strings:

```
List<string> nameList = new List<string>() { "Chris", "Kathryn", "Bill" };
```

# Adding Items to a List

To add items to an existing `List` object, you use the `Add` method. For example, the following statements create a `List` object and add a series of strings to it:

```
List<string> nameList = new List<string>();
nameList.Add("Chris");
nameList.Add("Kathryn");
nameList.Add("Bill");
```

After these statements execute, the `nameList` object will hold the three strings "Chris", "Kathryn", and "Bill".

The items that are stored in a `List` have a corresponding index. The index specifies the item's location in the `List`, so it is much like an array subscript. The first item that is added to a `List` is stored at index 0. The next item that is added to the `List` is stored at index 1, and so forth. After the previously shown statements execute, "Chris" is stored at index 0, "Kathryn" is stored at index 1, and "Bill" is stored at index 2.

# The Count Property

A `List` object has a `Count` property that holds the number of items stored in the `List`. For example, the following statement uses the `Count` property to display the number of items stored in `nameList`:

```
MessageBox.Show("The List has " + nameList.Count +
" objects stored in it.");
```

Assuming that `nameList` holds the strings "Chris", "Kathryn", and "Bill", the following statement will be displayed in a message box:

```
The List has 3 objects stored in it.
```