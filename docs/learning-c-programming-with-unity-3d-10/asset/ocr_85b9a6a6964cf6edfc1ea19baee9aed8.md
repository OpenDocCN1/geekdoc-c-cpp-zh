NOTE: You may also notice the pattern in which uppercase and lowercase letters are used. This is referred to as either BumpyCase or CamelCase. Sometimes, the leading letter is lowercase, in which case it will look like headlessCamelCase rather than NormalCamelCase. Many long debates arise between programmers as to which is correct, but in the end either one will do. Because C# is case sensitive, you and anyone helping you should agree whether or not to use a leading uppercase letter. These differences usually come from where a person learned how to write software or who taught that person. The use of intermixed uppercase and lowercase is a part of programming style. Style also includes how white space is used.

When you name variables in Unity 3D the use of CamelCase or BumpyCase will automatically separate the different words indicated by an uppercase letter in the Inspector panel. This doesn't actually affect how the declaration was written. This will only change how your variable's name appears in the Unity 3D editor.

# 3.10.1 Using Variables in Unity 3D

Open the UsingVariables project in Unity 3D to follow along. Unity 3D is a great way to demonstrate how these variables work. When you add variables of different types and Unity 3D parses the information, the variables will show up in Unity 3D editor. The Inspector panel we looked at before is useful for a great number of reasons.

![](bbox=[0.2, 0.43, 0.75, 0.75])

I've added int SomeInt; and then an int OtherInt = 7; on the line after. To make these visible to the editor we need to add the keyword "Public" before the variable in MonoDevelop.

```
public int SomeInt;
public int OtherInt = 7;
```

The keyword public is used to share data outside of the class's encapsulation. With the public keyword added before the int keyword, the SomeInt and OtherInt will now appear in the Inspector panel in Unity 3D editor. Don't forget to save the file before jumping back to Unity 3D to observe the changes.