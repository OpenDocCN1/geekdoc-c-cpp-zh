![](bbox=[0.335, 0.088, 0.655, 0.365])

Figure 3.3: Results of a Call to the GlobalMemoryStatus Function

# 3.3.6 Type of Types versus Type of Parameters

As far as data types and parameter passing are concerned, there are two related but different concepts to keep straight. One concept deals with value type versus reference type. Another concept deals with passing by-value parameters versus passing by-reference parameters. The two topics are related (hence the similar names), but they are different.

Value types are often passed by value. This means a complete copy gets put on the stack, and the called method can make any change without affecting the original. But be careful! Large structures passed by value involve a lot of copying. In such a case, it might make sense to pass the value type by reference.

Reference types are often passed by value as well. But what gets passed is a reference (a pointer) to the object, not a copy of the object. Any change made by the called method is reflected in what the caller sees automatically. Reference types are very rarely passed by reference because that would mean passing a pointer to a pointer. Strings and arrays, which are both reference types, are normally by-value parameters.7

As we discussed earlier in this chapter, strings are a special case. When passed as parameters, they are more like value types—if the called method

7. We say "normally" because it is possible to pass a string by reference, in which case there are two levels of indirection: a pointer to a pointer to the string. An array can also be passed by reference, which creates a pointer to a pointer to the array.