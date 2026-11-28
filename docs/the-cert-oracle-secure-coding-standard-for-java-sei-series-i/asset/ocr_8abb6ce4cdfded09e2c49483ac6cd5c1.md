```
filter(t);
}});
}
// Default implementations of setExceptionReporter() and report()
}
```

Other threads can see the this reference of the outer class because it is published by the inner class. Furthermore, the issue described in the noncompliant code example for handlers will resurface if the class is subclassed.

# Compliant Solution

Use a private constructor and a public static factory method to safely publish the exception reporter that invokes a filter() method from within the constructor [Goetz 2006a].

```
public class DefaultExceptionReporter implements ExceptionReporter {
private final DefaultExceptionReporter defaultER;

private DefaultExceptionReporter(ExceptionReporter excr) {
defaultER = new DefaultExceptionReporter(excr) {
public void report(Throwable t) {
filter(t);
}
};
}

public static DefaultExceptionReporter newInstance(
ExceptionReporter excr) {
DefaultExceptionReporter der = new DefaultExceptionReporter(excr);
excr.setExceptionReporter(der.defaultER);
return der;
}
// Default implementations of setExceptionReporter() and report()
}
```

Because the constructor is private, untrusted code cannot create instances of the class; consequently, the this reference cannot escape. Using a public static factory method to create new instances also protects against untrusted manipulation of internal object