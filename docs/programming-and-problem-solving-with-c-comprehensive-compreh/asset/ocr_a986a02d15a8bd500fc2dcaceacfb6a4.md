```
int gamma;            // Global variable
int main()
{
    gamma = 3;
    .
    .
}
void SomeFunc()
{
    gamma = 5;
    .
    .
}
```

When a function declares a local identifier with the same name as a global identifier, the local identifier takes precedence within the function. This principle is called **name precedence** or **name hiding**.

> **Name precedence** The precedence that a local identifier in a function has over a global identifier with the same name in any references that the function makes to that identifier; also called name hiding.

Here's an example that uses both local and global declarations: