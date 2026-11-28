
FileReader in;
// initialize stream
char c;
while ((c = (char) in.read()) != -1) {
// ...
}

### Compliant Solution (char)

Use a variable of type int to capture the return value of the character input method. When the value returned by read() is not -1, it can be safely cast to type char.

```
FileReader in;
// initialize stream
int inbuff;
char data;
while ((inbuff = in.read()) != -1) {
data = (char) inbuff;
// ...
}
```

### Risk Assessment

Historically, using a narrow type to capture the return value of a byte input method has resulted in significant vulnerabilities, including command injection attacks; see CA-1996-22 advisory.¹ Consequently, the severity of this error is high.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| FIO08-J | high | probable | medium | P1 | L1 |

Automated Detection Some static analysis tools can detect violations of this rule.

### Related Guidelines

- CERT C Secure Coding Standard FIO34-C. Use int to capture the return value of character IO functions
- CERT C++ Secure Coding Standard FIO34-CPP. Use int to capture the return value of character IO functions

1. http://www.cert.org/advisories/CA-1996-22.html

### Bibliography

- [API 2006] Class InputStream
- [JLS 2005] §4.2 Primitive Types and Values
- [Pugh 2008] Waiting for the End

## FIO09-J. Do not rely on the write() method to output integers outside the range 0 to 255

The write() method, defined in the class java.io.OutputStream, takes an argument of type int the value of which must be in the range 0 to 255. Because a value of type int could be outside this range, failure to range check can result in the truncation of the higher-order bits of the argument.

The general contract for the write() method says that it writes one byte to the output stream. The byte to be written constitutes the eight lower-order bits of the argument b, passed to the write() method; the 24 high-order bits of b are ignored (see [API 2006] java.io.OutputStream.write() for more information).

### Noncompliant Code Example

This noncompliant code example accepts a value from the user without validating it. Any value that is not in the range of 0 to 255 is truncated. For instance, write(303) prints / on ASCII-based systems because the lower-order 8 bits of 303 are used while the 24 high-order bits are ignored (303 % 256 = 47, which is the ASCII code for /). That is, the result is the remainder of the input divided by 256.

```
class ConsoleWrite {
  public static void main(String[] args) {
    // Any input value > 255 will result in unexpected output
    System.out.write(Integer.valueOf(args[0]));
    System.out.flush();
  }
}
```

### Compliant Solution (Range-Check Inputs)

This compliant solution prints the corresponding character only if the input integer is in the proper range. If the input is outside the representable range of an int, the Integer.valueOf() method throws a NumberFormatException. If the input can be represented by an int but is outside the range required by write(), this code throws an ArithmeticException.

```
class FileWrite {
  public static void main(String[] args)
    throws NumberFormatException, IOException {
  // Perform range checking
  int value = Integer.valueOf(args[0]);
  if (value < 0 || value > 255) {
    throw new ArithmeticException("Value is out of range");
  }
  System.out.write(value);
  System.out.flush();
  }
}
```

### Compliant Solution (writeInt())

This compliant solution uses the writeInt() method of the DataOutputStream class, which can output the entire range of values representable as an int.

```
class FileWrite {
  public static void main(String[] args)
    throws NumberFormatException, IOException {
  DataOutputStream dos = new DataOutputStream(System.out);
  dos.writeInt(Integer.valueOf(args[0].toString()));
  System.out.flush();
  }
}
```

### Risk Assessment

Using the write() method to output integers outside the range 0 to 255 will result in truncation.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| FIO09-J | low | unlikely | medium | P2 | L3 |

Automated Detection Automated detection of all uses of the write() method is straightforward. Sound determination of whether the truncating behavior is correct is not feasible in the general case. Heuristic checks could be useful.

### Related Guidelines

MITRE CWE CWE-252. Unchecked return value

### Bibliography

[API 2006] Method write()

[Harold 1999]

## FIO10-J. Ensure the array is filled when using read() to fill an array

The contracts of the read methods for the InputStream and Reader classes and their subclasses are complicated with regard to filling byte or character arrays. According to the Java API [API 2006] for the class InputStream, the read(byte[] b, int off, int len) method provides the following behavior:

The default implementation of this method blocks until the requested amount of input data len has been read, end of file is detected, or an exception is thrown. Subclasses are encouraged to provide a more efficient implementation of this method.

However, the read(byte[] b) method:

reads some number of bytes from the input stream and stores them into the buffer array b. The number of bytes actually read is returned as an integer. The number of bytes read is, at most, equal to the length of b.

The read() methods return as soon as they find available input data. As a result, these methods can stop reading data before the array is filled because the available data may be insufficient to fill the array.

Ignoring the result returned by the read() methods is a violation of rule EXP00-J. Security issues can arise even when return values are considered because the default behavior of the read() methods lacks any guarantee that the entire buffer array is filled. Consequently, when using read() to fill an array, the program must check the return value of read() and must handle the case where the array is only partially filled. In such cases, the program may try to fill the rest of the array, or work only with the subset of the array that was filled, or throw an exception.

This rule applies only to read() methods that take an array argument. To read a single byte, use the InputStream.read() method that takes no arguments and returns an int. To read a single character, use a Reader.read() method that takes no arguments and returns the character read as an int.

### Noncompliant Code Example (read())

This noncompliant code example attempts to read 1024 bytes encoded in UTF-8 from an InputStream and return them as a String. It explicitly specifies the character encoding used to build the string, in compliance with rule IDS13-J.

```
public static String readBytes(InputStream in) throws IOException {
    byte[] data = new byte[1024];
    if ((in.read(data)) == -1) {
        throw new EOFException();
    }
    return new String(data, "UTF-8");
}
```

The programmer's misunderstanding of the general contract of the read() method can result in failure to read the intended data in full. It is possible that the data is less than 1024 bytes long and that additional data is available from the input stream.

### Compliant Solution (Multiple Calls to read())

This compliant solution reads all the desired bytes into its buffer, accounting for the total number of bytes read and adjusting the remaining bytes' offset, consequently ensuring that the required data is read in full. It also avoids splitting multibyte encoded characters across buffers by deferring construction of the result string until the data has been fully read. (See rule IDS10-J.) for more information.

```
public static String readBytes(InputStream in) throws IOException {
    int offset = 0;
    int bytesRead = 0;
    byte[] data = new byte[1024];
    while ((bytesRead = in.read(data, offset, data.length - offset))
        != -1) {
        offset += bytesRead;
        if (offset >= data.length) {
            break;
        }
    }
    String str = new String(data, "UTF-8");
    return str;
}
```
