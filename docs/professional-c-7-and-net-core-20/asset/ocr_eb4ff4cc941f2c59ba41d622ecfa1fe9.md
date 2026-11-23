```
IL_006b: ldtoken    [System_Console]System.Console
IL_0070: call      class [System_Console]System.ConsoleType [System.Runtime]System.Type::GetTypeFromHandle(valuetype [System.Runtime]System.
RuntimeTypeHandle)
IL_0065: ldc.i4.0
IL_0066: idlil
IL_006b: callvirt  object DecompileSample.DynamicClass::DynValue
IL_0070: callvirt  class [System_Console]System.IO.TextWriter [System_Console]System.Console::get_Out()
IL_007b: call      void [System_Console]System.Console::WriteLine(class [System_Console]System.IO.TextWriter, object)
IL_0080: nop
IL_0081: ret
IL_0075: pop
IL_0076: ret
} // end of method Program::Main
```

It's to say that the C# compiler is doing a little extra work to support the dynamic type. Looking at the generated code, you can see references to System.Runtime.CompilerServices.CallSite and System.Runtime.CompilerServices.CallSiteBinder.

The callSite is a type that handles the lookup at runtime. When a call is made on a dynamic object at run-time, something has to code to that object to determine whether the member really exists. The call site caches this information, so the lookup doesn't have to be performed repeatedly. Without this process, performance in looping structures would be questionable.

After the CallSite does the member lookup, the CallSiteBinder is invoked. It takes the information from the call site and generates an expression tree representing the operation to which the binder is bound.

There is obviously a lot going on here. Great care has been taken to optimize what would appear to be a very complex operation. Clearly, using the dynamic type can be useful, but it does come with a price.

# DYNAMICOBJECT AND EXPANDOOBJECT

What if you want to create your own dynamic object? You have a couple of options for doing that: by deriving from DynamicObject or by using ExpandoObject. Using DynamicObject is a little more work than using ExpandoObject because with DynamicObject you have to override a couple of methods. ExpandoObject is a sealed class that is ready to use.

# DynamicObject

Consider an object that represents a person. Normally, you would define properties for the first name, middle name, and last name. Now imagine the capability to build that object during runtime, with the system having no prior knowledge of what properties the object might have or what methods the object might support. That's what having a DynamicObject-based object can provide. There might be very few times when you need this sort of functionality, but until now the C# language had no way of accommodating such a requirement (code file DynamicSamples/DynamicSample/WroxDynamicObject.cs):

```
public class WroxDynamicObject : DynamicObject
{
    private Dictionary<string, object> _dynamicData =
        new Dictionary<string, object>();
}
public override bool TryGetMember(GetMemberBinder binder, out object result)
{
    bool success = false;
    result = null;
    if (_dynamicData.ContainsKey(binder.Name))
    {
```