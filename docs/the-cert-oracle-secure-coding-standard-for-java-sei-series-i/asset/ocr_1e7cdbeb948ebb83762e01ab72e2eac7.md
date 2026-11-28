# Noncompliant Code Example (Nonlocal Instance Field)

This noncompliant code example declares and allocates a HashMap instance field that is used only in the doSomething() method.

```
public class Storer {
 private HashMap<Integer,String> hm = new HashMap<Integer, String>();

 private void doSomething() {
 // hm is used only here and never referenced again
 hm.put(1, "java");
 // ...
 }
}
```

Programmers may be surprised that the HashMap persists for the entire lifetime of the Storer instance.

# Compliant Solution (Reduce Scope of Instance Field)

This compliant solution declares the HashMap as a local variable within the doSomething() method. The hm local variable is eliminated after the method returns. When the local variable holds the only reference to the HashMap, the garbage collector can reclaim its associated storage.

```
public class Storer {
 private void doSomething() {
 HashMap<Integer,String> hm = new HashMap<Integer, String>();
 hm.put(1,"java");
 // ...
 }
}
```

Localizing or confining the instance field to a narrower scope simplifies garbage collection; today's generational garbage collectors perform well with short-lived objects.

# Noncompliant Code Example (Lapsed Listener)

This noncompliant code example, known as the Lapsed Listener [Goetz 2005a], demonstrates unintentional object retention. The button continues to hold a reference of the reader object after completion of the readSomething() method, even though the reader