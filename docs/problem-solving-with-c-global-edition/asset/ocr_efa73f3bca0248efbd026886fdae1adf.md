has a different member function called open. The class ofstream also has a member function named precision, but the class ifstream has no member function named precision. You have already been using the member function precision with the stream cout, but we will discuss it in more detail later.

When you call a member function in a program, you always specify an object, usually by writing the object name and a dot before the function name, as in the following example:

```
in_stream.open("infile.dat");
```

One reason for naming the object is that the function can have some effect on the object. In the preceding example, the call to the function open connects the file infile.dat to the stream in_stream, so it needs to know the name of this stream.

In a function call, such as

```
in_stream.open("infile.dat");
```

the dot is called the dot operator and the object named before the dot is referred to as the calling object. In some ways the calling object is like an additional argument to the function—the function can change the calling object as if it were an argument—but the calling object plays an even larger role in the function call. The calling object determines the meaning of the function name. The compiler uses the type of the calling object to determine the meaning of the function name. For example, in the earlier call to open, the type of the object in_stream determines the meaning of the function name open.

# Calling a member function

# Calling a Member Function

# SYNTAX

```
Calling_Object.Member_Function_Name(Argument_List);
```

# EXAMPLES

```
in_stream.open("infile.dat");
out_stream.open("outfile.dat");
out_stream.precision(2);
```

The meaning of the Member_Function_Name is determined by the class of (that is, the type of) the Calling_Object.

# Classes and Objects

An object is a variable that has functions associated with it. These functions are called member functions. A class is a type whose variables are objects. The object's class (that is, the type of the object) determines which member functions the object has.