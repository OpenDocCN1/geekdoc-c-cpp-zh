```
}
class DotnetComponent {
    [default] interface _DotnetComponent;
    interface IObject;
    interface IWelcome;
    interface IMath;
};

[
    odl,
    uuid(2B36C1BF-61F7-3E84-87E2-EAB52144046D),
    hidden,
    dual,
    oleautomation,
    custom(0F21F359-AB84-41E8-9A78-36D10D6D2F9,
    "Wrox.ProCSharp.Interop.Server.DotnetComponent")
]
interface _DotnetComponent : IDispatch {
};
```

There are quite a few defaults for generating the type library. However, often it is advantageous to change some of the default .NET to COM mappings. This can be done with several attributes in the System.Runtime.InteropServices namespaces.

# COM Interop Attributes

Applying attributes from the namespace System.Runtime.InteropServices to classes, interfaces, or methods allows you to change the implementation of the CCW. The following table lists these attributes and their descriptions.

| ATTRIBUTE | DESCRIPTION |
| :--- | :--- |
| Guid | This attribute can be assigned to the assembly, interfaces, and classes. Using the Guid as an assembly attribute defines the type-library ID, applying it to interfaces defines the interface ID (IID), and setting the attribute to a class defines the class ID (CLSID). The unique IDs that must be defined with this attribute can be created with the utility guidgen. The CLSID and type-library IDs are changed automatically with every build. If you don't want to change them with every build, you can fix this by using this attribute with a fixed GUID. Changing the GUID is a breaking change, for example, if a method is added or removed, or some parameters are changed. Because with the II D should change with every new version of this interface, this is a very good default behavior, and usually there's no need to apply the IID with the Guid attribute. The only time you want to apply a fixed IID for an interface is when the .NET interface is an exact representation of an existing COM interface, and the COM client already expects this identifier. |
| ProgId | This attribute can be applied to a class to specify what name should be used when the object is configured in the registry. |
| ComVisible | With the Assembly Information settings of the Project properties you can configure if all the types of the assembly should be visible by COM. By default this setting is false which is a good default that makes it necessary to explicitly mark the classes, interfaces, methods, and properties that are visible to create a COM component. In case the default setting is changed to make all types visible by COM, you can set the ComVisible attribute to false for the types where a COM representation should not be created. |