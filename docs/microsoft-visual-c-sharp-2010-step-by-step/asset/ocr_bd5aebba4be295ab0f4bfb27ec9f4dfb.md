| To | Do this |
| :--- | :--- |
| Declare a const field | Write the keyword `const` before the declaration of the field, and omit the `static` keyword. For example:
`class Math`
`{
...
public const double PI = ...;`
`}` |
| Access a static field | Write the name of the class, followed by a period, followed by the name of the `static` field. For example:
`double area = Math.PI * radius * radius;` |