# Quick reference

| To | Do this |
| --- | --- |
| Implement an operator | Write the keywords public and static, followed by the return type, followed by the operator keyword, followed by the operator symbol being declared, followed by the appropriate parameters between parentheses. Implement the logic for the operator in the body of the method. For example:

```
public static Complex
{
    public static bool operator==(Complex lhs, Complex rhs)
    {
        ... // Implement logic for == operator
    }
    ...
}``` |
| Define a conversion operator | Write the keywords public and static, followed by the keyword implicit or explicit, followed by the operator keyword, followed by the type the data is being converted to, followed by the type the data is being converted from as a single parameter between parentheses. For example:

```
struct Complex
{
    ...
    public static implicit operator Complex(int from)
    {
        ... // code to convert from an int
    }
    ...
}``` |