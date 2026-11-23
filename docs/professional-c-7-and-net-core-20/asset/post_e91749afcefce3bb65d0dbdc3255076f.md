
```
IL_006b: ldtoken    [System.Console]System.Console
IL_0070: call      class [System.Console]System.Type [System.Runtime]System.Type::GetTypeFromHandle(valuetype [System.Runtime]System.
RuntimeTypeHandle)
IL_0065: ldc.i4.0
IL_0066: idlil
IL_006b: callvirt  object DecompileSample.DynamicClass::DynValue
IL_0070: callvirt  class [System.Console]System.IO.TextWriter [System.Console]System.Console::get_Out()
IL_007b: call      void [System.Console]System.Console::WriteLine(class [System.Console]System.IO.TextWriter, object)
IL_0080: nop
IL_0081: ret
IL_0075: pop
IL_0076: ret
} // end of method Program::Main
```

It is to say that the C# compiler is doing a little extra work to support the dynamic type. Looking at the generated code, you can see references to System.Runtime.CompilerServices.CallSite and System.Runtime.CompilerServices.CallSiteBinder.

The call site is a type that handles the lookup at runtime. When a call is made on a dynamic object at run-time, something has to code to that object to determine whether the member really exists. The call site caches this information, so the lookup doesn't have to be performed repeatedly. Without this process, performance in looping structures would be questionable.

After the CallSite does the member lookup, the CallSiteBinder is invoked. It takes the information from the call site and generates an expression tree representing the operation to which the binder is bound.

There is obviously a lot going on here. Great care has been taken to optimize what would appear to be a very complex operation. Clearly, using the dynamic type can be useful, but it does come with a price.

## DYNAMICOBJECT AND EXPANDOOBJECT

What if you want to create your own dynamic object? You have a couple of options for doing that: by deriving from DynamicObject or by using ExpandoObject. Using DynamicObject is a little more work than using ExpandoObject because with DynamicObject you have to override a couple of methods. ExpandoObject is a sealed class that is ready to use.

### DynamicObject

Consider an object that represents a person. Normally, you would define properties for the first name, middle name, and last name. Now imagine the capability to build that object during runtime, with the system having no prior knowledge of what properties the object might have or what methods the object might support. That's what having a DynamicObject-based object can provide. There might be very few times when you need this sort of functionality, but until now the C# language had no way of accommodating such a requirement (code file DynamicSamples/DynamicSample/WroxDynamicObject.cs):

```csharp
public class WroxDynamicObject : DynamicObject
{
    private Dictionary<string, object> _dynamicData =
        new Dictionary<string, object>();
public override bool TryGetMember(GetMemberBinder binder, out object result)
{
    bool success = false;
    result = null;
    if (_dynamicData.ContainsKey(binder.Name))
    {
```

First look at what the DynamicObject looks like (code file DynamicSamples/DynamicSample/WroxDynamicObject.cs):

In this example, you're overriding three methods: TrySetMember, TryGetMember, and TryInvokeMember.

TrySetMember adds the new method, property, or field to the object. In this case, you store the member information in a Dictionary object. The SetMemberBinder object that is passed into the TrySetMember method contains the Name property, which is used to identify the element in the Dictionary.

The TryGetMember retrieves the object stored in the Dictionary based on the GetMemberBinder Name property.

Here is the code that makes use of the new dynamic object just created (code file DynamicSamples/DynamicSample/Program.cs):

```csharp
dynamic wroxDyn = new WroxDynamicObject();
wroxDyn.FirstName = "Bugs";
wroxDyn.LastName = "Bunny";
Console.WriteLine(wroxDyn.GetType());
Console.WriteLine("{0} {1}", wroxDyn.FirstName, wroxDyn.LastName);
```

It looks simple enough, but where is the call to the methods you override? That's where .NET helps. DynamicObject handles the binding for you, all you have to do is reference the properties FirstName and LastName as if they were there all the time.

You can also easily add a method. You can use the same WroxDynamicObject and add a GetTomorrowDate method to it. It takes a DateTime object and returns a date string representing the next day. Here's the code:

```csharp
dynamic wroxDyn = new WroxDynamicObject();
Func<DateTime, string> GetTomorrow = today => today.AddDays(1).ToShortDateString();
wroxDyn.GetTomorrowDate = GetTomorrow;
Console.WriteLine("Tomorrow is {0}", wroxDyn.GetTomorrowDate(DateTime.Now));
```

You create the delegate GetTomorrow using Func<T, TResult>. The method delegate represents the call to AddDays. One day is added to the Date that is passed in, and a string of that date is returned. The delegate is then set to GetTomorrowDate on the wroxDyn object. The last line calls the new method, passing in the current day's date. Hence the dynamic magic and you have an object with a valid method.

## ExpandoObject

ExpandoObject works similarly to the `WroxDynamicObject` created in the previous section. The difference is that you don't have to override any methods, as shown in the following code example (code file DynamicSamples/DynamicSample/wroxDynamicObject.cs):

```csharp
static void DoExpando()
{
    dynamic expObj = new ExpandoObject();
    expObj.FirstName = "Daffy";
    expObj.LastName = "Duck";
    Console.WriteLine("{0} {1}", expObj.FirstName, expObj.LastName);
    Func<DateTime, string> GetTomorrow = today =>
        today.AddDays(1).ToShortDateString();

    expObj.GetTomorrow = GetTomorrow;
    Console.WriteLine("Tomorrow is {0}", expObj.GetTomorrow(DateTime.Now));
    expObj.Friends = new List<Person>() { new Person() { FirstName = "Bob", LastName = "Jones" } };
    expObj.Friends.Add(new Person() { FirstName = "Robert", LastName = "Jones" });
    expObj.Friends.Add(new Person() { FirstName = "Bobby", LastName = "Jones" });
    foreach (Person friend in expObj.Friends)
        Console.WriteLine("{0} {1}", friend.FirstName, friend.LastName);
}
```

Notice that this code is almost identical to what you did earlier. You add a FirstName and LastName property, add a GetTomorrow function, and then do one additional thing: add a collection of Person objects as a property of the object.

At first glance it might seem that this is no different from using the dynamic type, but there are a couple of subtle differences that are important. First, you can't just create an empty dynamic typed object. The dynamic type must have something assigned to it. For example, the following code won't work:

```csharp
dynamic obj;
dynamic obj.FirstName = "Joe";
```

As shown in the previous example, this is possible with ExpandoObject.

Second, because the dynamic type has to have something assigned to it, it reports back the type assigned to it if you do a `GetType` call. For example, if you assign an int, it reports back that it is an int. This doesn't happen with `ExpandoObject` or an object derived from `DynamicObject`.

If you have to control the addition and access of properties in your dynamic object, then deriving from `DynamicObject` is your best option. With `DynamicObject`, you can use several methods to override and control exactly how the object interacts with the runtime. For other cases, using the dynamic type or the `ExpandoObject` might be appropriate.

Following is another example of using dynamic and `ExpandoObject`. Assume that the requirement is to develop a general-purpose comma-separated values (CSV) file parsing tool. You won't know from one execution to another what data will be in the file, only that the values will be comma-separated and that the first line will contain the field names.

First, open the file and read in the stream. You can use a simple helper method to do this (code file DynamicSamples/DynamicFileReader/DynamicFileHelper.cs):

```csharp
public class DynamicFileHelper
{
    //...
    private StreamReader OpenFile(string fileName)
```
