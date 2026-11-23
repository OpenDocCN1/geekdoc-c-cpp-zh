| CATEGORY | OPERATORS | RESTRICTIONS |
| :--- | :--- | :--- |
| Arithmetic binary | +, -, *, /, % | None. |
| Arithmetic unary | +, -, ++, -- | None. |
| Bitwise binary | &, |, ^, ~, <<, >> | None. |
| Bitwise unary | !, ~true, false | The true and false operators must be overloaded as a pair. |
| Comparison | ==, !=, >, <, >=, <= | Comparison operators must be overloaded in pairs. |
| Assignment | +=, -=, *=, /=, %=, >>=, <<=, &=, ^=, |=, = | You cannot explicitly overload these operators; they are overridden implicitly when you override the individual operators such as +, -, %, and so on. |
| Index | [] | You cannot overload the index operator directly. The indexer member type, discussed in Chapter 2, allows you to support the index operator on your classes and structs. |
| Cast | () | You cannot overload the cast operator directly. User-defined casts (discussed next) allow you to define custom cast behavior. |

# USER-DEFINED CASTS

Earlier in this chapter (see the “Explicit Conversions” section), you learned that you can convert values between predefined data types through a process of casting. You also saw that C# allows two different types of casts: implicit and explicit. This section looks at these types of casts.

For an explicit cast, you explicitly mark the cast in your code by writing the destination data type inside parentheses:

```
int i = 3;
long l = i; // implicit
short s = (short)l; // explicit
```

For the predefined data types, explicit casts are required where there is a risk that the cast might fail or some data might be lost. The following are some examples:

+   - When converting from an int to a short, the short might not be large enough to hold the value of the int.
+   - When converting from signed to unsigned data types, incorrect results will be returned if the signed variable holds a negative value.
+   - When converting from floating-point to integer data types, the fractional part of the number will be lost.
+   - When converting from a nullable type to a non-nullable type, a value of null will cause an exception.

By making the cast explicit in your code, C# forces you to affirm that you understand there is a risk of data loss, and therefore presumably you have written code to take this into account.

Because C# allows you to define your own data types (structs and classes), it follows that you will need the facility to support casts to and from those data types. The mechanism is that you can define a cast as a member operator of one of the relevant classes. Your cast operator must be marked as either implicit or explicit to indicate how you are intending it to be used. The expectation is that you follow the same guidelines as for the predefined casts: if you know that the cast is always safe no matter what the value held by the source variable, then you define it as implicit. If, however, you know there is a risk of something