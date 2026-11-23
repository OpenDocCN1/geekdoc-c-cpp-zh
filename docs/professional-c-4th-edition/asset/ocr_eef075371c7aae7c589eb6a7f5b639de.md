The process helper() function needs an instance of true_type or false_type as a second parameter, so that is the reason for the two empty parentheses behind ::type. Note that the two overloaded process_helper() functions use nameless parameters of type true_type and false_type. They are nameless because they don't use those parameters inside their function body. These parameters are only used for function overload resolution.

The code can be tested as follows:

```
process(123);
process(2.2);
process("Test's");
```

Here is the output:

123 is an integral type.
2.2 is a non-integral type.
Test is a non-integral type.

The previous example could be written as a single function template as follows. However, that doesn't demonstrate how to use type traits to select different overloads based on a type.

```
template<typename T>
void process(const T& t)
{
    if constexpr (is_integral_v<T>) {
        cout << t << " is an integral type." << endl;
    } else {
        cout << t << " is a non-integral type." << endl;
    }
}
```

# Using Type Relations

Some examples of type relations are is_same, is_base_of, and is_convertible. This section gives an example of how to use is_same; the other type relations work similarly.

The following same() function template uses the is_same type trait to figure out whether or not the two given arguments are of the same type, and outputs an appropriate message:

```
template<typename T1, typename T2>
void same(const T1& t1, const T2& t2)
{
    bool areTypesTheSame = is_same_v<T1, T2>;
    cout << "" << t1 << " == " << t1 << " and " << t2 << " are ";
    cout << (areTypesTheSame ? "the same types." : "different types.") << endl;
}
```

```
int main()
{
    same(1, 32);
    same(1, 3.01);
    same(3.01, "Test's");
}
```