# How to declare a value type that can contain null values

```
int? quantity;
quantity = null;
quantity = 0;
quantity = 20;

decimal? salesTotal = null,
bool? isValid = null;

Terms? paymentTerm = null;

// string? message = null; // not necessary or allowed
```

# Two properties that work with nullable types

| Property | Description |
| :--- | :--- |
| HasValue | Returns a true value if the nullable type contains a value. Returns a false value if the nullable type is null. |
| Value | Returns the value of the nullable type. |

# How to check if a nullable value type contains a value

```
bool hasValue = quantity.HasValue;
```

# How to get the value of a nullable type

```
int qty = quantity.Value;
```

# How to use nullable types in arithmetic expressions

```
decimal? sales1 = 3267.58m;
decimal? sales2 = null;
decimal? salesTotal = sales1 + sales2; // result = null
```

# Description

+   - A nullable type is a value type that can store a null value. Null values are typically used to indicate that the value of the variable is unknown.
+   - To declare a nullable type, code a question mark (?) immediately after the keyword for the value type.
+   - If you use a variable with a nullable type in an arithmetic expression and the value of the variable is null, the result of the arithmetic expression is always null.
+   - You can only declare value types as nullable types. However, because reference types (such as strings) can store null values by default, there’s no need to declare reference types as nullable, and your code won’t compile if you try to do that.