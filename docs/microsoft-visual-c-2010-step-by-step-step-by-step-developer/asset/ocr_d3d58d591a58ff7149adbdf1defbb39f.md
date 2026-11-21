| Implement a method in a derived class that overrides an inherited virtual method | Use the override keyword when declaring the method in the derived class. For example:
class Whale : Mammal
{
    public override void Breathe()
    {
        ...
    }
    ...
} |
| Define an extension method for a type | Add a static public method to a static class. The first parameter must be of the type being extended, preceded by the this keyword. For example:
static class Util
{
    public static int Negate(this int i)
    {
        return -i;
    }
} |