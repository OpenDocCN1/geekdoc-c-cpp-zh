# MSC03-J. Never hard code sensitive information

Hard coding sensitive information, such as passwords, server IP addresses, and encryption keys can expose the information to attackers. Anyone who has access to the class files can decompile them and discover the sensitive information. Consequently, programs must not hard code sensitive information.

Hard coding sensitive information also increases the need to manage and accommodate changes to the code. For example, changing a hard-coded password in a deployed program may require distribution of a patch [Chess 2007].

# Noncompliant Code Example

This noncompliant code example includes a hard-coded server IP address in a constant String.

```
class IPAddress {
    String ipAddress = new String("172.16.254.1");
    public static void main(String[] args) {
        // ...
    }
}
```

A malicious user can use the javap -c IPAddress command to disassemble the class and discover the hard-coded server IP address. The output of the disassembler reveals the server IP address 172.16.254.1 in clear text:

```
Compiled from "IPAddress.java"
class IPAddress extends java.lang.Object{
java.lang.String ipAddress;

IPAddress();
Code:
 0: aload_0
 1: invokespecial #1; //Method java/lang/Object."<init>":()V
 4: aload_0
 5: new #2; //class java/lang/String
 8: dup
 9: ldc #3; //String 172.16.254.1
 11: invokespecial #4; //Method java/lang/String."<init>":(Ljava/lang/String;)V
 14: putfield #5; //Field IPAddress:Ljava/lang/String;
 17: return
```