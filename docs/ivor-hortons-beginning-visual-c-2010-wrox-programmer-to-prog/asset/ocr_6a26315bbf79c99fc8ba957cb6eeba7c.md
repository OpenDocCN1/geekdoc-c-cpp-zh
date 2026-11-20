is assigned each of the names in the toBeFound array in turn. Within the loop, you search for the current name with the statement:

```
```
result = Array::BinarySearch(names, name); // Search names array
```
```

This returns the index of the element from names that contains name, or a negative integer if the name is not found. You then test the result and produce the output in the if statement:

```
```
if(result<0)
{
    Console.WriteLine("{0} was not found.", name); // Check the result
}
else
    Console.WriteLine("{0} weighs {1} lbs.", name, weights[result]);
```
```

Because the ordering of the weights array was determined by the ordering of the names array, you are able to index the weights array with result, the index position in the names array where name was found. You can see from the output that “Fred” was not found in the names array.

When the binary search operation fails, the value returned is not just any old negative value. It is, in fact, the bitwise complement of the index position of the first element that is greater than the object you are searching for, or the bitwise complement of the Length property of the array if no element is greater than the object sought. Knowing this, you can use the BinarySearch() function to work out where you should insert a new object in an array, and still maintain the order of the elements. Suppose you wanted to insert “Fred” in the names array. You can find the index position where it should be inserted with these statements:

```
```
array<String^>^ names = { "Jill", "Ted", "Mary", "Eve", "Bill",
                          "Al", "Ned", "Zoe", "Dan", "Jean"};
Array::Sort(names);
String^ name = "L'Fred";
int position = Array::BinarySearch(names, name);
if(position<0) // If it is negative
    position = ~position; // flip the bits to get the insert index
```
```

If the result of the search is negative, flipping all the bits gives you the index position of where the new name should be inserted. If the result is positive, the bits give you the index position of where the new name is identical to the name at this position, and you can use the result as the new position directly.

You can now copy the names array into a new array that has one more element, and use the position value to insert name at the appropriate place:

```
```
array<String^>^ newNames = gcnew array<String^>(names->Length+1);
// Copy elements from names to newNames
for(int i = 0 ; i<position ; i++)
    newNames[i] = names[i];
newNames[position] = name; // Copy the new element
if(position<names->Length) // If any elements remain in
    for(int i = position ; i<names->Length ; i++) // names
        newNames[i+1] = names[i]; // copy them to newNames
```
```