# Common properties and methods of the SortedList<> class

| Indexer | Description |
|---|---|
| [Key] | Gets or sets the value of the element with the specified key. |
| Property | Description |
| Keys | Gets a collection that contains the keys in the list. |
| Values | Gets a collection that contains the values in the list. |
| Capacity | Gets or sets the number of elements the list can hold. |
| Count | Gets the number of elements in the list. |
| Method | Description |
| Add(key, value) | Adds an element with the specified key and value to the sorted list. |
| Clear() | Removes all elements from the sorted list. |
| ContainsKey(key) | Returns a Boolean value that indicates whether or not the sorted list contains the specified key. |
| ContainsValue(value) | Returns a Boolean value that indicates whether or not the sorted list contains the specified value. |
| Remove(key) | Removes the element with the specified key from the sorted list. |
| RemoveAt(index) | Removes the element at the specified index from the sorted list. |

# Properties of the KeyValuePair<K,V> structure

| Property | Description |
|---|---|
| Key | The key for the SortedList item. |
| Value | The value associated with the key. |

# Code that creates and loads a sorted list

```
SortedList<String^, double>^ salesList = gcnew SortedList<String^, double>(4);
salesList->Add("Adams", 3275.68);
salesList->Add("Pinkle", 4398.55);
salesList->Add("LewisJ", 5289.75);
salesList->Add("PotterB", 1933.98);
```

# Code that looks up a value in the sorted list based on a key

```
String^ employeeKey = "LewisJ";
double salesTotal = salesList[employeeKey];
```

# Code that converts the sorted list to a tab-delimited string

```
String^ salesTableString = "";
for each (KeyValuePair<String^, double> employeeSalesEntry in salesList)
{
    salesTableString += employeeSalesEntry.Key + "\t" +
        employeeSalesEntry.Value + "\n";
}
MessageBox::Show(salesTableString, "Employee Sales Totals");
```