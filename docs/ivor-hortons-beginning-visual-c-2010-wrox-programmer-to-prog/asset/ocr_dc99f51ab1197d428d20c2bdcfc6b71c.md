```
public:
    [NonSerialized]int value;
    // Rest of the class definition...
)
```

Here, the serialization process will not attempt to serialize the value member of a MyClass object. For this to compile, you need a using declaration for the System::Runtime::Serialization namespace.

Although marking a data member as non-serializable avoids the possibility of the serialization process failing with types you cannot serialize, it does not solve the problem of serializing the objects unless the non-serialized data can be happily omitted when you come to reconstruct the object when it is deserialized. You will typically want to take some special action in relation to the non-serialized fields.

You use the OnSerializing attribute to mark a class function that you want to be called when the serialization of an object begins. You can also identify a function that is to be called after an object has been serialized, by marking it with the OnSerialized attribute. This gives you an opportunity to do something about the non-serialized fields. For example:

```
[Serializable]
public ref class MyClass
{
    public:
    [NonSerialized]
    ProblemType^ anoObject;

    [OnSerializing]
    void FixXonNonSerializedData(StreamingContext context)
    {
        // Code to do what is necessary for anoObject before serialization...
    }

    [OnSerialized]
    void PostSerialization(StreamingContext context)
    {
        // Code to do what is necessary after serialization...
    }
} // Rest of the class definition...
```

When a MyClass object is serialized, the FixNonSerializedData() function will be called before the object is serialized, and the code in here will deal with the problem of anoObject not being serialized, perhaps by allowing some other data to be serialized that will enable anoObject to be reconstructed when the MyClass object is deserialized. The PostSerialization() function will be called after a MyClass object has been serialized. The function that you mark with either the OnSerializing or the OnSerialized attribute must have a void return type and a parameter of type StreamingContext. The StreamingContext object that is passed to the function when it is called is a struct containing information about the source and destination, but you won't need to use this in CLR Sketcher.