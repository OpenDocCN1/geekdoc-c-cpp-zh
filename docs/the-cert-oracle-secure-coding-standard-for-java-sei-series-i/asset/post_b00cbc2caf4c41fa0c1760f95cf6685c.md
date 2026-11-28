
### Noncompliant Code Example

This noncompliant code example [Hornig 2007] attempts to append a string to a text file in the specified encoding. This is erroneous because the String may contain unrepresentable characters.

```java
// Corrupts data on errors
public static void toFile_bad(String charset, String filename,
String string) throws IOException {
FileOutputStream stream = new FileOutputStream(filename, true);
OutputStreamWriter writer = new OutputStreamWriter(stream, charset);
writer.write(string, 0, string.length());
writer.close();
}
```

### Compliant Solution

This compliant solution [Hornig 2007] uses the CharsetEncoder class to perform the required function.

```java
public static void toFile_good(String filename, String string,
String charset) throws IOException {
Charset cs = Charset.forName(charset);
CharsetEncoder coder = cs.newEncoder();
FileOutputStream stream = new FileOutputStream(filename, true);
OutputStreamWriter writer = new OutputStreamWriter(stream, coder);
writer.write(string, 0, string.length());
writer.close();
}
```

Use the FileInputStream and InputStreamReader objects to read back the data from the file. The InputStreamReader accepts an optional CharsetDecoder argument, which must be the same as that previously used for writing to the file.

### Risk Assessment

Use of nonstandard methods for performing character-set-related conversions can lead to loss of data.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| IDS12-J | low | probable | medium | P4 | L3 |

### Related Guidelines

MITRE CWE CWE-838. Inappropriate encoding for output context CWE-116. Improper encoding or escaping of output

### Bibliography

[API 2006] Class String [Hornig 2007] Global Problem Areas: Character Encodings

## IDS13-J. Use compatible encodings on both sides of file or network I/O

Every Java platform has a default character encoding. The available encodings are listed in the Supported Encodings document [Encodings 2006]. A conversion between characters and sequences of bytes requires a character encoding to specify the details of the conversion. Such conversions use the system default encoding in the absence of an explicitly specified encoding. When characters are converted into an array of bytes to be sent as output, transmitted across some communication channel, input, and converted back into characters, compatible encodings must be used on both sides of the conversation. Disagreement over character encodings can cause data corruption.

According to the Java API [API 2006] for the String class:

> > The length of the new String is a function of the charset, and for that reason may not be equal to the length of the byte array. The behavior of this constructor when the given bytes are not valid in the given charset is unspecified.

Binary data that is expected to be a valid string may be read and converted to a string by exception FIO11-EX0.

### Noncompliant Code Example

This noncompliant code example reads a byte array and converts it into a String using the platform's default character encoding. When the default encoding differs from the encoding that was used to produce the byte array, the resulting String is likely to be incorrect. Undefined behavior can occur when some of the input lacks a valid character representation in the default encoding.

```java
FileInputStream fis = null;
try {
    fis = new FileInputStream("SomeFile");
    DataInputStream dis = new DataInputStream(fis);
    byte[] data = new byte[1024];
    dis.readFully(data);
    String result = new String(data);
} catch (IOException x) {
    // handle error
} finally {
    if (fis != null) {
        try {
            fis.close();
        } catch (IOException x) {
            // Forward to handler
        }
    }
}
```

### Compliant Solution

This compliant solution explicitly specifies the intended character encoding in the second argument to the String constructor.

```java
FileInputStream fis = null;
try {
    fis = new FileInputStream("SomeFile");
    DataInputStream dis = new DataInputStream(fis);
    byte[] data = new byte[1024];
    dis.readFully(data);
    String result = new String(data, encoding); // for example, "UTF-16LE"
} catch (IOException x) {
    // handle error
} finally {
    if (fis != null) {
        try {
            fis.close();
        } catch (IOException x) {
            // Forward to handler
        }
    }
}
```

### Exceptions

IDS13-EX0: An explicit character encoding may be omitted on the receiving side when the data is produced by a Java application that uses the same platform and default character encoding and is communicated over a secure communication channel (see MSC00-J for more information).

### Risk Assessment

Failure to specify the character encoding while performing file or network I/O can result in corrupted data.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| IDS13-J | low | unlikely | medium | P2 | L3 |

Automated Detection Sound automated detection of this vulnerability is not feasible.

### Bibliography

[Encodings 2006]

This page intentionally left blank

## Declarations and Initialization (DCL)

### Rules

| Rule | Page |
| :--- | :--- |
| DCL00-J. Prevent class initialization cycles | 75 |
| DCL01-J. Do not reuse public identifiers from the Java Standard Library | 79 |
| DCL02-J. Declare all enhanced for statement loop variables final | 81 |

### Risk Assessment Summary

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| DCL00-J | low | unlikely | medium | P2 | L3 |
| DCL01-J | low | unlikely | medium | P2 | L3 |
| DCL02-J | low | unlikely | low | P3 | L3 |

### DCL00-J. Prevent class initialization cycles

According to the Java Language Specification (JLS), §12.4, “Initialization of Classes and Interfaces” [JLS 2005]:

Initialization of a class consists of executing its static initializers and the initializers for static fields (class variables) declared in the class.

In other words, the presence of a static field triggers the initialization of a class. However, a static field could also depend on the static initialization of another class, possibly creating an initialization cycle. The JLS also states in 8.8.3.2, “Initializers for Class Variables” [JLS 2005]:

At run time, static variables that are final and that are initialized with compile-time constant values are initialized first.

This statement can be misleading because it is inapplicable to instances that use values of static final fields that are initialized at a later stage. Declaring a field to be static final is insufficient to guarantee that it is fully initialized before being read.

Programs in general should—and in security-sensitive programs must—eliminate all class initialization cycles.

### Noncompliant Code Example (Intraclass Cycle)

This noncompliant code example contains an intraclass initialization cycle.

```java
public class Cycle {
private final int balance;
private static final Cycle c = new Cycle();
// Random deposit
private static final int deposit = (int) (Math.random() * 100);

public Cycle() {
balance = deposit - 10; // Subtract processing fee
}

public static void main(String[] args) {
System.out.println("The account balance is: " + c.balance);
}
}
```

The Cycle class declares a private static final class variable, which is initialized to a new instance of the Cycle class. Static initializers are guaranteed to be invoked once before the first use of a static class member or the first invocation of a constructor.

The programmer's intent is to calculate the account balance by subtracting the processing fee from the deposited amount. However, the initialization of the c class variable happens before the deposit field is initialized because it appears lexically before the initialization of the deposit field. Consequently, the value of deposit seen by the constructor,
