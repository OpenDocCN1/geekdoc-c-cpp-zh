
cs1.setTime(new Date());
// Date of last Sunday (before now)
cs1.set(Calendar.DAY_OF_WEEK, Calendar.SUNDAY);
// Wed Dec 31 19:00:00 EST 1969
CalendarSubClass cs2 = new CalendarSubClass();
// expected to print true
System.out.println(cs1.after(cs2));
}

// Implementation of other Calendar abstract methods
}

The java.util.Calendar class provides a compareTo() method and an after() method. The after() method is documented in the Java API Reference [API 2006] as follows:

The after() method returns whether this Calendar represents a time after the time represented by the specified Object. This method is equivalent to compareTo(when) > 0 if and only if when is a Calendar instance. Otherwise, the method returns false.

The documentation fails to state whether after() invokes compareTo() or whether compareTo() invokes after(). In the Oracle JDK 1.6 implementation, the source code for after() is as follows:

```java
public boolean after(Object when) {
    return when instanceof Calendar
        && compareTo((Calendar) when) > 0;
}
```

In this case, the two objects are initially compared using the overriding CalendarSubClass.after() method. This invokes the superclass Calendar.after() method to perform the remainder of the comparison. But the Calendar.after() method internally calls the compareTo() method, which delegates to CalendarSubClass.compareTo(). Consequently, CalendarSubClass.after() actually calls CalendarSubClass.compareTo() and returns false.

The developer of the subclass was unaware of the implementation details of Calendar.after() and incorrectly assumed that the superclass's after() method would invoke only the superclass's methods without invoking overriding methods from the subclass. Rule MET05-J describes similar programming errors.

Such errors generally occur because the developer made assumptions about the implementation-specific details of the superclass. Even when these assumptions are initially correct, implementation details of the superclass may change without warning.

## Compliant Solution (Calendar)

This compliant solution uses a design pattern called composition and forwarding (sometimes also called delegation) [Lieberman 1986], [Gamma 1995, p. 20]. The compliant solution introduces a new forwarder class that contains a private member field of the Calendar type; this is composition rather than inheritance. In this example, the field refers to CalendarImplementation, a concrete instantiable implementation of the abstract Calendar class. The compliant solution also introduces a wrapper class called CompositeCalendar that provides the same overridden methods found in the CalendarSubclass from the preceding noncompliant code example.

```java
class CalendarImplementation extends Calendar {
  // ...
}

// Class ForwardingCalendar
public class ForwardingCalendar {
  private final CalendarImplementation c;

  public ForwardingCalendar(CalendarImplementation c) {
    this.c = c;
  }

  CalendarImplementation getCalendarImplementation() {
    return c;
  }

  public boolean after(Object when) {
    return c.after(when);
  }

  public int compareTo(Calendar anotherCalendar) {
    // CalendarImplementation.compareTo() will be called
    return c.compareTo(anotherCalendar);
  }
}

class CompositeCalendar extends ForwardingCalendar {
  public CompositeCalendar(CalendarImplementation ci) {
    super(ci);
  }

  @Override public boolean after(Object when) {
    // This will call the overridden version, i.e.
    // CompositeCalendar.compareTo();
    if (when instanceof Calendar &&
        super.compareTo((Calendar)when) == 0) {
      // return true if it is the first day of week
      return true;
    }
  }

// Does not compare with first day of week any longer;
// Uses default comparison with epoch
return super.after(when);
}

@Override public int compareTo(Calendar anotherCalendar) {
    return compareDays(
        super.getCalendarImplementation().getFirstDayOfWeek(),
        anotherCalendar.getFirstDayOfWeek());
}

private int compareDays(int currentFirstDayOfWeek,
                        int anotherFirstDayOfWeek) {
    return (currentFirstDayOfWeek > anotherFirstDayOfWeek ? 1
        : (currentFirstDayOfWeek == anotherFirstDayOfWeek ? 0 : -1);
}

public static void main(String[] args) {
    CalendarImplementation cil = new CalendarImplementation();
    cil.setTime(new Date());
    // Day of last Sunday (before now)
    cil.set(Calendar.DAY_OF_WEEK, Calendar.SUNDAY);

    CalendarImplementation ci2 = new CalendarImplementation();
    CompositeCalendar c = new CompositeCalendar(cil);
    // expected to print true
    System.out.println(c.after(ci2));
}
}
```

Note that each method of the class ForwardingCalendar redirects to methods of the contained CalendarImplementation class, from which it receives return values; this is the forwarding mechanism. The ForwardingCalendar class is largely independent of the implementation of the class CalendarImplementation. Consequently, future changes to CalendarImplementation are unlikely to break ForwardingCalendar and are also unlikely to break CompositeCalendar. Invocations of the overriding after() method of CompositeCalendar perform the necessary comparison by using the CalendarImplementation.compareTo() method as required. Using super.after(when) forwards to ForwardingCalendar, which invokes the CalendarImplementation.after() method as required. As a result, java.util.Calendar.after() invokes the Calendar.compareTo() method as required, resulting in the program correctly printing true.

## Risk Assessment

Modifying a superclass without considering the effect on subclasses can introduce vulnerabilities. Subclasses that are developed without awareness of the superclass implementation can be subject to erratic behavior, resulting in inconsistent data state and mismanaged control flow.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| OBJ02-J | medium | probable | high | P4 | L3 |

## Automated Detection

Sound automated detection is not currently feasible.

## Related Vulnerabilities

The introduction of the entrySet() method in the java.util.Hashtable superclass in JDK 1.2 left the java.security.Provider subclass vulnerable to a security attack. The Provider class extends java.util.Properties, which in turn extends Hashtable. The Provider class maps a cryptographic algorithm name (for example, "RSA") to a class that provides its implementation. The Provider class inherits the put() and remove() methods from Hashtable and adds security manager checks to each. These checks ensure that malicious code cannot add or remove the mappings. When entrySet() was introduced, it became possible for untrusted code to remove the mappings from the hashtable because Provider failed to override this method to provide the necessary security manager check [SCG 2009]. This is commonly known as the fragile class hierarchy problem.

## Related Guidelines

- Secure Coding Guidelines for the Java Programming Language, Version 3.0 Guideline 1-3. Understand how a superclass can affect subclass behavior

## Bibliography

- [API 2006] Class Calendar
- [Bloch 2008] Item 16. Favor composition over inheritance
- [Gamma 1995] Design Patterns, Elements of Reusable Object-Oriented Software
- [Lieberman 1986] Using prototypical objects to implement shared behavior in object-oriented systems

## OBJ03-J. Do not mix generic with nongeneric raw types in new code

Generically typed code can be freely used with raw types when attempting to preserve compatibility between nongeneric legacy code and newer generic code. Using raw types with generic code causes most Java compilers to issue “unchecked” warnings but still compile the code. When generic and nongeneric types are used together correctly, these warnings can be ignored; at other times, these warnings can denote potentially unsafe operations.

According to the Java Language Specification, §4.8, “Raw Types” [JLS 2005]:

The use of raw types is allowed only as a concession to compatibility of legacy code. The use of raw types in code written after the introduction of genericity into the Java programming language is strongly discouraged. It is possible that future versions of the Java programming language will disallow the use of raw types.

When a parameterized type tries to access an object that is not of the parameterized type, heap pollution occurs. For instance, consider the following code snippet.

```
List l = new ArrayList();
List<String> ls = l; // Produces unchecked warning
```

It is insufficient to rely on unchecked warnings alone to detect violations of this rule. According to the Java Language Specification, §4.12.2.1, “Heap Pollution” [JLS 2005]:

Note that this does not imply that heap pollution only occurs if an unchecked warning actually occurred. It is possible to run a program where some of the binaries were compiled by a compiler for an older version of the Java programming language, or by a compiler that allows the unchecked warnings to be suppressed. This practice is unhealthy at best.

Extending legacy classes and making the overriding methods generic fails because this is disallowed by the Java Language Specification.

### Noncompliant Code Example

This noncompliant code example compiles but produces an unchecked warning because the raw type of the List.add() method is used (the list parameter in the addToList() method) rather than the parameterized type.

```java
class ListUtility {
    private static void addToList(List list, Object obj) {
        list.add(obj); // Unchecked warning
    }

    public static void main(String[] args) {
        List<String> list = new ArrayList<String> ();
        addToList(list, 1);
        System.out.println(list.get(0));
    }
}
```
