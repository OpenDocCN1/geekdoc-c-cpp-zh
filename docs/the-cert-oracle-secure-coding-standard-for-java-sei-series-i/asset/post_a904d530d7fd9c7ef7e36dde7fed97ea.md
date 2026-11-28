
for (int i = 0; i < 10; i++) {
    list2.add(i + 1000);
}

// Count matching values
int counter = 0;
for (int i = 0; i < 10; i++) {
    if (list1.get(i).equals(list2.get(i))) { // uses 'equals()'
        counter++;
    }
}

// Print the counter: 10 in this example
System.out.println(counter);
}

### Noncompliant Code Example (new Boolean)

In this noncompliant code example, constructors for class Boolean return distinct, newly instantiated objects. Using the reference equality operators in place of value comparisons will yield unexpected results.

```java
public void exampleEqualOperator() {
    Boolean b1 = new Boolean("true");
    Boolean b2 = new Boolean("true");

    if (b1 == b2) { // never equal
        System.out.println("Never printed");
    }
}
```

### Compliant Solution (new Boolean)

In this compliant solution, the values of autoboxed Boolean variables may be compared using the reference equality operators because the Java language guarantees that the Boolean type is fully memoized. Consequently, these objects are guaranteed to be singletons.

```java
public void exampleEqualOperator() {
    Boolean b1 = true; // Or Boolean.TRUE
    Boolean b2 = true; // Or Boolean.TRUE

    if (b1 == b2) { // always equal
        System.out.println("Will always be printed");
    }
}
```

### Exceptions

EXP03-EX0: In the unusual case where a program is guaranteed to execute only on a single implementation, it is permissible to depend on implementation-specific ranges of memoized values.

### Risk Assessment

Using the equivalence operators to compare values of boxed primitives can lead to erroneous comparisons.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| EXP03-J | low | likely | medium | P6 | L2 |

### Automated Detection

Detection of all uses of the reference equality operators on boxed primitive objects is straightforward. Determining the correctness of such uses is infeasible in the general case.

### Related Guidelines

- MITRE CWE: CWE-595. Comparison of object references instead of object contents
- CWE-597. Use of wrong operator in string comparison

### Bibliography

- [Bloch 2009] 4, Searching for the One
- [JLS 2005] §5.1.7, Boxing Conversion
- [Pugh 2009] Using == to Compare Objects Rather than .equals

## EXP04-J. Ensure that autoboxed values have the intended type

A boxing conversion converts the value of a primitive type to the corresponding value of the reference type. One example is the automatic conversion from int to Integer [JLS 2005]. This is convenient in cases where an object parameter is required, such as with collection classes like Map and List. Another use case is for interoperation with methods that require their parameters to be object references rather than primitive types. Automatic conversion to the resulting wrapper types also reduces clutter in code.

Expressions autobox into the intended type when the reference type causing the boxing conversion is one of the specific numeric wrapper types (for example, Boolean, Byte, Character, Short, Integer, Long, Float, or Double). However, autoboxing can produce unexpected results when the reference type causing the boxing conversion is nonspecific (for example, Number or Object) and the value being converted is the result of an expression that mixes primitive numeric types. In this latter case, the specific wrapper type that results from the boxing conversion is chosen on the basis of the numeric promotion rules governing the expression evaluation. Consequently, programs that use primitive arithmetic expressions as actual arguments passed to method parameters that have nonspecific reference types must cast the expression to the intended primitive numeric type before the boxing conversion takes place (unless the intended reference type is the resulting type of the expression).

### Noncompliant Code Example

This noncompliant Code example prints 100 as the size of the HashSet rather than the expected result (1). The combination of values of types short and int in the operation i-1 causes the result to be autoboxed into an object of type Integer rather than one of type Short. The HashSet contains only values of type Short; the code attempts to remove objects of type Integer. Consequently, the remove() operation accomplishes nothing.

```java
public class ShortSet {
  public static void main(String[] args) {
    HashSet<Short> s = new HashSet<Short>();
    for (short i = 0; i < 100; i++) {
      s.add(i);
      s.remove(i - 1); // tries to remove an Integer
    }
    System.out.println(s.size());
  }
}
```

The language's type checking guarantees that only values of type Short can be inserted into the HashSet. Nevertheless, programmers are free to attempt to remove an object of any type because Collections<E>.remove() accepts an argument of type Object rather than of type E. Such behavior can result in unintended object retention or memory leaks [Tectalk 2007].

### Compliant Solution

Objects removed from a collection must share the type of the elements of the collection. Numeric promotion and autoboxing can produce unexpected object types. This compliant solution uses an explicit cast to short that matches the intended boxed type.

```java
public class ShortSet {
    public static void main(String[] args) {
        HashSet<Short> s = new HashSet<Short>();
        for (short i = 0; i < 100; i++) {
            s.add(i);
            s.remove((short)(i - 1)); // removes a Short
        }
        System.out.println(s.size());
    }
}
```

### Risk Assessment

Allowing autoboxing to produce objects of an unintended type can cause silent failures with some APIs, such as the Collections library. These failures can result in unintended object retention, memory leaks, or incorrect program operation.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| EXP04-J | low | probable | low | P6 | L2 |

### Automated Detection

Detection of invocations of Collection.remove() whose operand fails to match the type of the elements of the underlying collection is straightforward. It is possible, although unlikely, that some of these invocations could be intended. The remainder are heuristically likely to be in error. Automated detection for other APIs could be possible.

### Bibliography

- [Core Java 2004] Chapter 5
- [JLS 2005] §5.1.7, Boxing Conversions
- [TechTalk 2007] The Joy of Sets

## EXP05-J. Do not write more than once to the same variable within an expression

According to the JLS, §15.7, “Evaluation Order” [JLS 2005]:

The Java programming language guarantees that the operands of operators appear to be evaluated in a specific evaluation order, namely, from left to right.

Section 15.7.3, “Evaluation Respects Parentheses and Precedence” adds:

Java programming language implementations must respect the order of evaluation as indicated explicitly by parentheses and implicitly by operator precedence.

When an expression contains side effects, these two requirements can yield unexpected results. Evaluation of the operands proceeds left-to-right, without regard to operator precedence rules and indicative parentheses; evaluation of the operators, however, obeys precedence rules and parentheses.

Expressions must not write to memory that they subsequently read and also must not write to any memory twice. Note that memory reads and writes can occur either directly in the expression from assignments or indirectly through side effects in methods called in the expression.

### Noncompliant Code Example (Order of Evaluation)

This noncompliant code example shows how side effects in expressions can lead to unanticipated outcomes. The programmer intends to write access control logic based on different threshold levels. Each user has a rating that must be above the threshold to be granted access. As shown, a simple method can calculate the rating. The get() method is expected to return a nonzero factor for users who are authorized and a zero value for those who are unauthorized.

In this case, the programmer expects the rightmost subexpression to evaluate first because the * operator has a higher precedence than the + operator. The parentheses reinforce this belief. These ideas lead to the incorrect conclusion that the right-hand side evaluates to zero whenever the get() method returns zero. The programmer expects number to be assigned 0 because of the rightmost number = get() subexpression. Consequently, the test in the left-hand subexpression is expected to reject the unprivileged user because the rating value (number) is below the threshold of 10.

However, the program grants access to the unauthorized user because evaluation of the side-effect-infested subexpressions follows the left-to-right ordering rule.
