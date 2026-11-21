```
```csharp
//Call the MarkText method with the 'For' string
bool found =
    txtDoc.MarkText("For", (int)vsFindOptions.vsFindOptionsPromStart);

//MarkText returns a Boolean flag indicating whether or not
//the search pattern was found in the TextDocument
if (found)
{
    MessageBox.Show("All instances of 'For' have been bookmarked.");
}
else
{
    MessageBox.Show("No instances of 'For' were found.");
}
}
```
```