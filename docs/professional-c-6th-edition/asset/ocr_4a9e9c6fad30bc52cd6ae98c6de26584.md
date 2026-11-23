```
println("result1 = {", result1.value_or(0));
auto result2 { parseInteger("123456789123456") };
if (!result2) { println("result2 contains an error: { }", result2.error()); }
auto result3 { parseInteger("abc") };
if (!result3) { println("result3 contains an error: { }", result3.error()); }
```

Here is the output:

```
result1 = 123456789
result1 = 123456789
result1 = 123456789
result2 contains an error: stoi argument out of range
result3 contains an error: invalid stoi argument
```

Additionally, expected supports monadic operations: `and_then()`, `transform()`, `or_else()`, and `transform_error()`. The first three are analogous to the monadic operations supported by optional.

+   - `transform(F)`: Returns an expected containing the result of invoking `F` with the expected value as argument if `*this` has an expected value; otherwise, just returns the expected as is
+   - `and_then(F)`: Returns the result (which must be an expected) of invoking `F` with the expected value as argument if `*this` has an expected value; otherwise, returns the expected as is
+   - `or_else(F)`: Returns `*this` if `*this` has an expected value; otherwise, returns the result (which must be an expected) of invoking `F` with the unexpected value as argument
+   - `transform_error(F)`: Returns `*this` if `*this` has an expected value; otherwise, returns an expected containing the unexpected value transformed by invoking `F` with the unexpected value as argument

Here is an example of using `and_then()` on an expected. Just as for monadic operations on optionals, there is no need to explicitly check whether the result of calling `parseInteger()` contains an expected value before applying the operation. The error handling is taken care of for you.

```
auto transformedResult { parseInteger("123456789")
.and_then([](int value) -> expected<int, strings { return value * 2; } }) };
```

The error type of expected can be any type you want. Returning multiple error types is also possible by using the variant vocabulary type discussed earlier in this chapter. For example, instead of returning a simple string, the `parseInteger()` function can return two different error types for the two error cases. The following version returns errors of two custom types `OutOfRange` and `InvalidArgument`:

```
expected<int, variant<OutOfRange, InvalidArgument>>
parseInteger(const string& str) { ... }
```

To conclude, it's clear that optional and expected are somewhat related. Use the following rule to decide which one to use in certain use cases.