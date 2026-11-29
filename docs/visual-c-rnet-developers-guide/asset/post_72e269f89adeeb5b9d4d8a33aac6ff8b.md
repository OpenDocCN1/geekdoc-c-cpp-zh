
## COM

If you've ever had to deal with the vast number of macros required to create a component,
you know that they can become confusing. While the Visual C++ wizards attempt to write as
much of the code for you as they can, there are always additions that you need to write.
Unfortunately, figuring out where to make the entries and how to format them is often more
like some kind of black art than science. In addition, if you make a mistake in filling out the
wizard entries, trying to overcome the problem can prove difficult, because the wizard-
generated code is difficult to read. The COM attributes overcome these problems by
replacing large numbers of macro entries with easier to read attributes. Consider this
example:

```
[ progid("CAgClass.coclass.1"), aggregates(__uuidof(CAgClass)) ]
class CMyClass
{
    void MyMethod(void);
};
```

The progid attribute specifies the program identifier—the human-readable dot syntax name
of an object. The compiler uses this information to locate information about the object in the
registry and learn more about it. You'll use this attribute when creating external references to
other objects on the client machine.

The aggregates attribute allows you to aggregate an existing component into the current
component. In this case, CAgClass will become part of CMyClass. Notice that we use the
__uuidof() function to obtain the universally unique identifier (UUID) of the existing class
from the registry. You could also enter the UUID directly.

> Tip
> You can't use the aggregates attribute alone—this attribute is always
> preceded by the coclass, progid, or vi_progid attributes. (If you use one of the
> three, the compiler will apply all three.) The progid and vi_progid descriptions
> appear in Table 13-2. We'll discuss the coclass attribute in the IDL section.
> However, it's important to realize that some attributes have dependencies—
> you can't use them alone. Always check for dependencies before using an
> attribute in your code.

The COM attributes are one of the more complex attribute groups. They're also one of the
best ways to improve developer productivity over the methods provided in previous versions
of Visual C++. You'll find that these attributes will at least halve the amount of code you write
for even simple code and will make your code infinitely easier to understand. Table 13-2
provides a list of common COM attributes and associated descriptions.

| Attribute | Description |
|---|---|
| aggregatable | Determines whether another control can aggregate this control. A component can disallow aggregation, allow both stand-alone and aggregated use, or require aggregated use. |
| aggregates | Shows that this control is aggregating another control. |
| com_interface_entry | Adds an interface to the current class. You define the interface separately from the class code. We'll discuss this issue in the IDL section. |
| implements_category | Identifies component categories implemented by the target class—in other words, the areas of functionality that the component supports. |
| progid | Specifies the program identifier of a control. |
| rdx | Creates or modifies a registry key. The parameters for this attribute include the key, value, and value type. |
| registration_script | Allows execution of a custom registration script. |
| requires_category | Identifies component categories required by the target class—in other words, the areas of functionality that a container must provide to use this component. |
| support_error_info | Specifies that the component will return detailed context-sensitive error information using the IErrorInfo interface. |
| synchronize | Synchronizes access to a method within the target class. |
| threading | Determines which threading model a class uses. Standard values include apartment, neutral, rental, single, free, and both. |
| vi_progid | Specifies the version-independent program identifier of a control. |

## Compiler

You won't currently find compiler attributes that control every aspect of compiler behavior. However, you'll find attributes that provide access to the functionality required for new features of Visual C++ and reduce the complexity of changing some existing features. You need to know about this attribute category if you want to work in a managed code environment. In short, the compiler attributes affect only certain compiler operations, but they're very important operations. Many of these attributes appear at the beginning of the file or in conjunction with specialty classes. Table 13-3 contains a list of the compiler attributes.

| Attribute | Description |
|---|---|
| emitidl | Determines if the compiler generates an IDL file based on IDL attributes (described in the IDL section). There are four possible emission conditions: true—the IDL is generated. false—the IDL isn't generated. restricted—allows IDL attributes without a module attribute—no IDL file generates. forced—overrides the restricted condition and forces the file to contain a module attribute. |
| event_receiver | Creates an event receiver. The event receiver can use the native, COM, or managed models for receiving events. The managed option will enforce .NET Framework requirements such as use of the garbage collector. |
| event_source | Creates an event source. The event source can use the native, COM, or managed models for sending events. The managed option will enforce .NET Framework requirements such as use of the garbage collector. |
| export | Places the target union, typedef, enum, or struct in the IDL file. |
| importidl | Allows placement of the target IDL file within the generated IDL file. |
| includelib | Defines the name of an IDL or H file that you want to place within the generated IDL file. |
| library_block | Places a construct, such as an interface description, within the generated IDL file. This ensures the construct is passed to the type library, even if you don't reference it. |
| no_injected_text | Prevents the compiler from injecting text as the result of using attributes within the code. This option assumes that the text is either not needed or that you injected it manually. For example, the /Fx compiler option uses this feature when creating merge files. |
| satype | Specifies the data type for a SAFEARRAY structure. |
| version | Specifies a class version number. |

## IDL

If you've ever spent an hour trying to debug a component only to find the IDL file has one bracket out of place, you know the frustration that IDL attributes will prevent. Using attributes, you can create components using far less code than ever before and you can ignore the IDL file completely. For example, you can create an interface within the main code file using just a few lines of code, as shown here:

```cpp
[ dual ]
__interface IMyInterface : IDispatch
{
    [id(1)] HRESULT MyMethod(void);
};
```

This dual interface contains a single method named MyMethod. The [ dual ] attribute defines the type of interface, while the __interface function defines the interface name (IMyInterface). Visual C++ automatically defines all of the required glue code for you. Of course, you can still use optional attributes to define alternative behaviors for both the interface and bundled methods.

The IDL file has always been an important and misunderstood part of the COM picture for Visual C++ developers. Let's look at another example of IDL attributes you'll see in Visual C++ .NET.

```
[ module( name="MyObject", type="EXE", version="1.1" ) ]
[ coclass, aggregatable( never ) ]
class CMyObject
{
    void MyMethod(void);
};
```

We're using several attributes in this case. The module attribute defines a library entry in the IDL file. You don't need to make the entry—Visual C++ handles it automatically for you. The library block will include an object name, type, and version in this case. The type property is interesting because it allows you to define the kind of component that you create. The example code will create an out-of-process server. If I had specified a property value of DLL, then the compiler would create an in-process server.

The second line of code includes two attributes that are being used together. The coclass attribute makes several important basic component entries in the IDL file. For example, it automatically creates code to register the component and to implement the IUnknown interface. The aggregatable attribute determines if you can use this component as part of a larger component. The example code shows that this will never happen with the component in question. You can also choose to allow both stand-alone and aggregated use or to disallow stand-alone use (the developer must incorporate the component into a greater whole).

As you can see, Microsoft designed the IDL attributes to reduce the amount of code you write and the opportunities for error. In addition, your code will compile faster and you have one less file to worry about (the IDL file) per class. Decreased coding is one of the most practical benefits of attributes since it has the greatest effect on developer productivity. Table 13-4 contains a list of the new IDL attributes—I haven't included attributes that appeared in the IDL files of older versions of Visual C++. The difference between the old IDL attributes and the new version of the same thing supplied with Visual C++ .NET is that you can now use the attributes within the application code.

| Attribute | Description |
|---|---|
| coclass | Creates a COM class. You'll use this attribute with many other attributes described in this chapter. In most cases, you must create the COM class before you can perform any other COM-related tasks. Whenever you use this attribute, Visual C++ will automatically generate the progid, threading, uuid, version, and vi_progid attributes if you don't specify them with the coclass attribute. |
| dispinterface | Defines an interface as a dispatch interface within the IDL file. There are many requirements for using this attribute. Make sure you understand dispatch interfaces before you use this attribute within your code. The usage of this attribute is a little different from the MIDL version with respect to formatting and coding requirements. |
| dual | Specifies the interface is a dual interface. This attribute affects the |
