In this example, you're overriding three methods: TrySetMember, TryGetMember, and TryInvokeMember.

TrySetMember adds the new method, property, or field to the object. In this case, you store the member information in a Dictionary object. The SetMemberBinder object that is passed into the TrySetMember method contains the Name property, which is used to identify the element in the Dictionary.

The TryGetMember retrieves the object stored in the Dictionary based on the GetMemberBinder Name property.

Here is the code that makes use of the new dynamic object just created:

```
```csharp
dynamic wxDyn = new WroxDynamicObject();
wxDyn.FirstName = "Bugs";
wxDyn.LastName = "Bunny";
Console.WriteLine(wxDyn.GetType());
Console.WriteLine("{0} {1}", wxDyn.FirstName, wxDyn.LastName);
```
```

It looks simple enough, but where is the call to the methods you override? That's where the .NET Framework helps. DynamicObject handles the binding for you; all you have to do is reference the properties FirstName and LastName as if they were there all the time.

Adding a method is also easily done. You can use the same WroxDynamicObject and add a GetTomorrowDate method to it. It takes a DateTime object and returns a date string representing the next day. Here's the code:

```
```csharp
dynamic wxDyn = new WroxDynamicObject();
Func<DateTime, string> GetTomorrow = today => today.AddDays(1).ToShortDateString();
wxDyn.GetTomorrowDate = GetTomorrow;
Console.WriteLine("Tomorrow is {0}", wxDyn.GetTomorrowDate(DateTime.Now));
```
```

You create the delegate GetTomorrow using Func<, TResult>. The method the delegate represents is the call to AddDays. One day is added to the date that is passed in, and a string of that date is returned. The delegate is then set to GetTomorrowDate on the wxDyn object. The last line calls the new method, passing in the current day's date. Hence the dynamic magic and you have an object with a valid method.

# ExpandoObject

ExpandoObject works similarly to the WroxDynamicObject created in the previous section. The difference is that you don't have to override any methods, as shown in the following code example:

```
```csharp
static void DoExpando()
{
    dynamic expObj = new ExpandoObject();
    expObj.FirstName = "Daffy";
    expObj.LastName = "Duck";
    Console.WriteLine("{0} {1}", expObj.FirstName + " " + expObj.LastName);
    Func<DateTime, string> GetTomorrow = today => today.AddDays(1).ToShortDateString();
    expObj.GetTomorrowDate = GetTomorrow;
    Console.WriteLine("Tomorrow is {0}", expObj.GetTomorrowDate(DateTime.Now));
    expObj.Friends = new List<Person>();
    expObj.Friends.Add(new Person() { FirstName = "Bob", LastName = "Jones" });
    expObj.Friends.Add(new Person() { FirstName = "Robert", LastName = "Jones" });
    expObj.Friends.Add(new Person() { FirstName = "Bobby", LastName = "Jones" });
    foreach (Person friend in expObj.Friends)
    {
        Console.WriteLine(friend.FirstName + " " + friend.LastName);
    }
}
```
```