```
float paycheckAmount;
```

# VB

Click here to view code image

```
Dim month As Byte
Dim year As Short
Dim paycheckAmount As Single
```

Of course, you can also define variables of other (more complex) types in the .NET Framework or types defined in your own class libraries. When you declare a variable, you can also assign it a default value or instantiate a new instance. The following shows an example.

# C#

Click here to view code image

```
byte month = 1;
short year = 2015;
float paycheckAmount = 0;
string name = "test";
Employee emp = new Employee();
```

# VB

Click here to view code image

```
Dim month As Byte = 1
Dim year As Short = 2015
Dim paycheckAmount As Single = 0
Dim name As String = "test"
Dim emp As Employee = New Employee()
```

# Type Conversion

Again, both VB and C# are strongly typed languages. Therefore, the variables you declare cannot be reused by assigning different type values. Rather, they must always represent the underlying type to which they were declared or a type deriving from the variable type. This can be problematic. Sometimes, for instance, you have an integer that you need to pass to a method that only accepts a string. Or you need to parse a string value into an integer for a calculation. These are all instances in which you need to convert one type to another.

There are two conversions that you can make: implicit and explicit. An implicit conversion happens when you pass a smaller value type into a larger type that can contain the smaller value. In this case, if no data is lost, the conversion is allowed. For example, you can pass a short into a long without issue. However, passing a float (or double) into an integer might result in data loss and is thus not allowed as an implicit conversion; you need to explicitly convert. For example, the following code converts an integer value to a double. This code does not throw a type conversion error. Rather, it converts using implicit conversion.

# C#

```
int intVal = 100;
double doubleVal = intVal;
```