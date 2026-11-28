Consequently, programs must not serialize inner classes.

Because none of these issues apply to static member classes, serialization of static member classes is permitted.

# Noncompliant Code Example

In this noncompliant code example, the fields contained within the outer class are serialized when the inner class is serialized.

```
public class OuterSer implements Serializable {
 private int rank;
 class InnerSer implements Serializable {
 protected String name;
 //...
 }
}
```

# Compliant Solution

The InnerSer class of this compliant solution deliberately fails to implement the Serializable interface.

```
public class OuterSer implements Serializable {
 private int rank;
 class InnerSer {
 protected String name;
 //...
 }
}
```

# Compliant Solution

The inner class may be declared static to prevent its serialization. A static inner class may also implement Serializable.

```
public class OuterSer implements Serializable {
 private int rank;
 static class InnerSer implements Serializable {
 protected String name;
 //...
 }
}
```