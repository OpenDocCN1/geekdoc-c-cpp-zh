# Three Uses of Function Parameters

Function parameters are used in three ways: for input only, for output only, and for both input and output. To show the use of parameters, Microsoft has standard notation in its documentation. Input-only parameters are marked [in]; output-only parameters are marked [out]; and parameters used for both input and output—a rare usage—are marked [in][out].

data are the same, a set that includes most integer types: signed and unsigned 8-bit, 16-bit, and 32-bit integers. Simple types can be passed either by value or by reference. In C#, a by-reference parameter is marked with the ref keyword. The keyword is used in two different places: in the function definition and in function calls. When ref does not appear, a parameter is a by-value parameter.

Some types can be passed only by reference, including 64-bit integers, single-precision floating-point numbers, and double-precision floating-point numbers. The Win32 call you call must be written to receive a pointer to these types.

Then there are the value types for which there is no built-in marshaling support. DateTime and Decimal values fall into this category. These types—like all data types—can be marshaled, but extra work is required. Table 3.3 summarizes the .NET Compact Framework’s built-in support for marshaling common .NET value types. Table 3.3 also shows whether a given type can be used for a valid return value. All 32-bit (4-byte) and narrower integers can be used as return values. If a data type cannot be used as a return value and if you need to receive data of that type from the called function, you might have to redefine your native-code function to retrieve the return value as a by-reference parameter.

Most items in Table 3.3 are self-explanatory and correspond to data types that exist across a wide range of programming environments. A few worth some extra mention are discussed further in the following subsections.

# 3.3.2.1 Boolean

Many Win32 functions return a Boolean value, as defined by the Win32 BOOL type. You might be tempted to use the .NET boolean type when building P/Invoke declarations because the names are the same. But you