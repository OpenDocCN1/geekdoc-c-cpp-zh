```
Private Sub RefType()
    Dim objX As System.Text.StringBuilder = New System.Text.StringBuilder("Hello World")
    Dim objY As System.Text.StringBuilder
    objY = objX
    objX.Replace("World", "Test")
    TextBox1.Text = objY & " " & objY.ToString()
End Sub
```

The output from this operation will be “Hello Test”, as shown in Figure 2-3, not “Hello World”. The previous example using points demonstrated that when one value type is assigned to another, the data stored on the stack is copied. Similarly, this example demonstrates what happens when an object is assigned to an object variable with objY on the stack. objY is associated with objX on the heap. However, what is copied in this case isn’t the actual data, but rather the address on the managed heap where the data is actually located. This means that objY and objX now reference the same data. When the data on the heap is changed, the data associated with every variable that holds a reference to that memory is changed. This is the default behavior of reference types, and is known as a shallow copy. Later in this chapter, you’ll see how this behavior has been overridden for strings (which perform a deep copy).

![](bbox=[0.65, 0.21, 0.93, 0.41])

FIGURE 2-2

The differences between value types and reference types go beyond how they behave when copied, and later in this chapter you’ll encounter some of the other features provided by objects. First, though, let’s take a closer look at some of the most commonly used value types and learn how .NET works with them.

# Primitive Types

Visual Basic, in common with other development languages, has a group of elements such as integers and strings that are termed primitive types. These primitive types are identified by keywords such as String, Long, and Integer, which are aliases for types defined by the .NET class library. This means that the line Dim I As Long is equivalent to the line Dim I As System.Int64

The reason why these two different declarations are available has to do with long-term planning for your application. In most cases (such as when Visual Basic transitioned to .NET), you want to use the short- Integer, and Long designations. When Visual Basic moved to .NET, the Integer type went from 16 bits to 32 bits. Code written with this Integer type would automatically use the larger value if you rewrote code in .NET. Interestingly enough, however, the Visual Basic Migration Wizard actually recast Visual Basic 6 Integer values to Visual Basic .NET Short values.

This is the same reason why Int16, Int32, and Int64 exist. These types specify a physical implementation; therefore, if your code is someday migrated to a version of .NET that maps the Integer value to Int64, then those values defined as Integer will reflect the new larger capacity, while those declared as Int32 will not. This could be important if your code were manipulating part of an interface where changing the physical size of the value could break the interface.

![](bbox=[0.65, 0.44, 0.93, 0.64])

FIGURE 2-3