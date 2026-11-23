It’s a sensible expectation that intVal and intVal2 in this example should be regarded as equal,
but in fact they are not. The following methods are needed in the Option<T> class to account for the
equality:

```
public static bool operator ==(Option<T> a, Option<T> b) {
    return a.HasValue == b.HasValue &&
        EqualityComparer<T>.Default.Equals(a.Value, b.Value);
}
```

```
public static bool operator !=(Option<T> a, Option<T> b) {
    return !(a == b);
}
```

```
public override int GetHashCode() {
    int hashCode = value.GetHashCode();
    if (hasValue)
        hashCode ^= value.GetHashCode();
    return hashCode;
}
```

```
public override bool Equals(object obj) {
    return base.Equals(obj);
}
```

There are two methods of real relevance here, the operator == implementation and GetHashCode.
Both take into account the possibility that there might not be any actual values, and then modify
the standard object behavior to return the correct results for the option type.

At this point, the whole system is functional (no pun intended). The only major difference to the
Option type in F# is that due to the more advanced type inference and generalization mechanisms in
F#, it’s not necessary to include an explicit type when using the None value. It would be great to be
able to write code like this in C# (written as a unit test for clarity):

```
var intVal = Option.Some(42);
var intValNothing = Option.None;

Assert.IsFalse(intVal == intValNothing);

var list = new List<Option<int>>();
list.Add(Option.Some(5));
list.Add(Option.None);
```

With a few more tricks, this is actually possible. First, the None member is introduced to the Option
class, and the one in Option<T> is changed to a private member. This is the final result of the class
Option:

```
public sealed class Option {
    private Option() { }

    public static Option<T> Some<T>(T value) {
```