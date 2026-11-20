# # Type Casting

In each assignment statement, it is important that the type of data on both sides of the operator (=) is the same. That is, if the variable on the left side of the operator is an **int**, the result of the expression on the right side should be **int**.

C# (by default) will try to do any conversions for you. When it can’t, an error message will be printed. In those cases, you need to explicitly **cast** the result. This means convert the right side to the same side as the left side. Assuming the desired type is **type**, the casting statement is: **leftSide = (type) rightSide;**

You can cast from any basic type (decimal and integer numbers) to any other basic type. Be careful when casting from higher precision numbers to lower precision numbers. Problems arise when you are outside the range of numbers.

There are times we need to convert one data type to another. Visual C# offers a wealth of functions that perform these conversions. Some of these functions are:

| Function | Description |
| :--- | :--- |
| **Convert.ToBoolean(Expression)** | Converts a numerical Expression to a **bool** data type (if Expression is nonzero, the result is true, otherwise the result is false) |
| **Convert.ToChar(Expression)** | Converts any valid single character string to a **char** data type |
| **Convert.DateTime(Expression)** | Converts any valid date or time Expression to a **DateTime** data type |
| **Convert.ToSingle(Expression)** | Converts an Expression to a **float** data type |
| **Convert.ToDouble(Expression)** | Converts an Expression to a **double** data type |
| **Convert.ToInt16(Expression)** | Converts an Expression to a **short** data type (any fractional part is rounded) |
| **Convert.ToInt32(Expression)** | Converts an Expression to an **int** data type (any fractional part is rounded) |
| **Convert.ToInt64(Expression)** | Converts an Expression to a **long** data type (any fractional part is rounded) |

We will use many of these conversion functions as we write code for our applications and examples. The Intellisense feature of the code window will usually direct us to the function we need.