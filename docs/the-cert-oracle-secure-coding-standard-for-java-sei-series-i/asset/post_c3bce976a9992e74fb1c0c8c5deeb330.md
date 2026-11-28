
when invoked during the static initialization of c, is the initial value of deposit (0) rather than the random value. As a result, the balance is always computed to be -10.

The JLS permits implementations to ignore the possibility of such recursive initialization cycles [Bloch 2005a].

### Compliant Solution (Intraclass Cycle)

This compliant solution changes the initialization order of the class Cycle so that the fields are initialized without creating any dependency cycles. Specifically, the initialization of c is placed lexically after the initialization of deposit so that it occurs temporally after deposit is fully initialized.

```
public class Cycle {
    private final int balance;
    // Random deposit
    private static final int deposit = (int) (Math.random() * 100);
    // Inserted after initialization of required fields
    private static final Cycle c = new Cycle();
    public Cycle() {
        balance = deposit - 10; // Subtract processing fee
    }
    public static void main(String[] args) {
        System.out.println("The account balance is: " + c.balance);
    }
}
```

Such initialization cycles become insidious when many fields are involved. Consequently, it is important to ensure that the control flow lacks such cycles.

Although this compliant solution prevents the initialization cycle, it depends on declaration order and is consequently fragile; later maintainers of the software may be unaware that the declaration order must be maintained to preserve correctness. Consequently, such dependencies must be clearly documented in the code.

### Noncompliant Code Example (Interclass Cycle)

This noncompliant code example declares two classes with static variables whose values depend on each other. The cycle is obvious when the classes are seen together (as here) but is easy to miss when viewing the classes separately.

```
class A {
public static final int a = B.b + 1;
// ...
}

class B {
public static final int b = A.a + 1;
// ...
}
```

The initialization order of the classes can vary and, consequently, cause computation of different values for A.a and B.b. When class A is initialized first, A.a will have the value 2, and B.b will have the value 1. These values will be reversed when class B is initialized first.

### Compliant Solution (Interclass Cycle)

This compliant solution breaks the interclass cycle by eliminating one of the dependencies.

```
class A {
public static final int a = 2;
// ...
}
// class B unchanged: b = A.a + 1
```

With the cycle broken, the initial values will always be A.a = 2 and B.b = 3, regardless of initialization order.

### Risk Assessment

Initialization cycles may lead to unexpected results.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| DCL00-J | low | unlikely | medium | P2 | L3 |

### Related Guidelines

The CERT C++ Secure Coding Standard
DCL14-CPP. Avoid assumptions about the initialization order between translation units
ISO/IEC TR 24772:2010
Initialization of variables [LAV]

### Bibliography

- [JLS 2005] §8.3.2.1, Initializers for Class Variables
- §12.4, Initialization of Classes and Interfaces
- [Bloch 2005a] Puzzle 49. Larger than life
- [MITRE 2009] CWE-665. Improper initialization

## DCL01-J. Do not reuse public identifiers from the Java Standard Library

Do not reuse the names of publicly visible identifiers, public utility classes, interfaces, or packages in the Java Standard Library.

When a developer uses an identifier that has the same name as a public class, such as Vector, a subsequent maintainer might be unaware that this identifier does not actually refer to java.util.Vector and might unintentionally use the custom Vector rather than the original java.util.Vector class. The custom type Vector can shadow a class name from java.util.Vector, as specified by the JLS, §6.3.2, “Obscured Declarations” [JLS 2005]. This can result in unexpected program behavior.

Well-defined import statements can resolve these issues. However, when reused name definitions are imported from other packages, use of the type-import-on-demand declaration (see the JLS, §7.5.2, “Type-Import-on-Demand Declaration” [JLS 2005]) can complicate a programmer’s attempt to determine which specific definition was intended to be used. Additionally, a common practice that can lead to errors is to produce the import statements after writing the code, often via automatic inclusion of import statements by an IDE. This creates further ambiguity with respect to the names. When a custom type is found earlier than the intended type in the Java include path, no further searches are conducted. Consequently, the wrong type is silently adopted.

### Noncompliant Code Example (Class Name)

This noncompliant code example implements a class that reuses the name of the class java.util.Vector. It attempts to introduce a different condition for the isEmpty() method for interfacing with native legacy code by overriding the corresponding method in java.util.Vector. Unexpected behavior can arise if a maintainer confuses the isEmpty() method with the java.util.Vector.isEmpty() method.

```java
class Vector {
private int val = 1;

public boolean isEmpty() {
if (val == 1) { // compares with 1 instead of 0
return true;
} else {
return false;
}
}
// other functionality is same as java.util.Vector
}

// import java.util.Vector; omitted
public class VectorUser {
public static void main(String[] args) {
Vector v = new Vector();
if (v.isEmpty()) {
System.out.println("Vector is empty");
}
}
}
```

### Compliant Solution (Class Name)

This compliant solution uses a different name for the class, preventing any potential shadowing of the class from the Java Standard Library.

```java
class MyVector {
// other code
}
```

When the developer and organization control the original shadowed class, it may be preferable to change the design strategy of the original in accordance with Bloch's Effective Java [Bloch 2008], Item 16, Prefer interfaces to abstract classes. Changing the original class into an interface would permit class MyVector to declare that it implements the hypothetical Vector interface. This would permit client code that intended to use MyVector to remain compatible with code that uses the original implementation of Vector.

### Risk Assessment

Public identifier reuse decreases the readability and maintainability of code.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| DCL01-J | low | unlikely | medium | P2 | L3 |

### Automated Detection

An automated tool can easily detect reuse of the set of names representing public classes or interfaces from the Java Standard Library.

### Related Guidelines

- The CERT C Secure Coding Standard PRE04-C. Do not reuse a standard header file name
- The CERT C++ Secure Coding Standard PRE04-CPP. Do not reuse a standard header file name

### Bibliography

- [JLS 2005] §6.3.2, Obscured Declarations §6.3.1, Shadowing Declarations §7.5.2, Type-Import-on-Demand Declaration §14.4.3, Shadowing of Names by Local Variables
- [FindBugs 2008]
- [Bloch 2005a] Puzzle 67. All strung out
- [Bloch 2008] Item 16. Prefer interfaces to abstract classes

## DCL02-J. Declare all enhanced for statement loop variables final

The enhanced for statement introduced in Java 5 (also known as the for-each idiom) is primarily used for iterating over collections of objects. Unlike the basic for statement, assignments to the loop variable fail to affect the loop's iteration order over the underlying set of objects. Consequently, assignments to the loop variable can have an effect other than what is intended by the developer. This provides yet another reason to avoid assigning to the loop variable in a for loop.

As detailed in the JLS, §14.14.2, “The Enhanced for Statement” [JLS 2005]:

```
for (ObjType obj : someIterableItem) {
    // ...
}
```

is equivalent to a basic for loop of the form

```
for (Iterator myIterator = someIterableItem.iterator();
     myIterator.hasNext();) {
    ObjType obj = myIterator.next();
    // ...
}
```

Consequently, an assignment to the loop variable is equivalent to modifying a variable local to the loop body whose initial value is the object referenced by the loop iterator. This modification is not necessarily erroneous, but can obscure the loop functionality or indicate a misunderstanding of the underlying implementation of the enhanced for statement.

Declare all enhanced for statement loop variables final. The final declaration causes Java compilers to flag and reject any assignments made to the loop variable.

### Noncompliant Code Example

This noncompliant code example attempts to process a collection of objects using an enhanced for loop. It further intends to skip processing one item in the collection.

```
Collection<ProcessObj> processThese = // ...

for (ProcessObj processMe: processThese) {
    if (someCondition) { // found the item to skip
        someCondition = false;
        processMe = processMe.getNext(); // attempt to skip to next item
    }
    processMe.doTheProcessing(); // process the object
}
```

The attempt to skip to the next item appears to succeed because the assignment is successful and the value of processMe is updated. Unlike a basic for loop, however, the assignment leaves the overall iteration order of the loop unchanged. Consequently, the object following the skipped object is processed twice.
