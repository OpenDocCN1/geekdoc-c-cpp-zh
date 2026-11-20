![](bbox=[0.11, 0.11, 0.19, 0.18])

Java makes an important distinction between primitive types and reference types.

+   - Primitive types are the data types defined by the language itself.
+   - Reference types are types defined by classes in the Java application programming interface (API) or by classes you create rather than by the language itself.

A key difference between a primitive type and a reference type is that the memory location associated with a primitive-type variable contains the actual value of the variable. As a result, primitive types are sometimes called value types. By contrast, the memory location associated with a reference-type variable contains an address (called a pointer) that indicates the memory location of the actual object. I explain reference types more fully in the section “Using Reference Types,” later in this chapter, so don’t worry if this explanation doesn’t make sense just yet.

![](bbox=[0.11, 0.41, 0.19, 0.5])

It isn’t quite true that reference types are defined by the Java API and not by the Java language specification. A few reference types, such as Object and String, are defined by classes in the API, but those classes are specified in the Java Language API. Also, a special type of variable called an array, which can hold multiple occurrences of primitive- or reference-type variables, is considered to be a reference type.

Java defines a total of eight primitive types, listed in Table 2-1. Of the eight primitive types, six are for numbers, one is for characters, and one is for true/false values.

| Type | Explanation |
| :--- | :--- |
| int | A 32-bit (4-byte) integer value |
| short | A 16-bit (2-byte) integer value |
| long | A 64-bit (8-byte) integer value |
| byte | An 8-bit (1-byte) integer value |
| float | A 32-bit (4-byte) floating-point value |
| double | A 64-bit (8-byte) floating-point value |
| char | A 16-bit character using the Unicode encoding scheme |
| boolean | A true or false value |