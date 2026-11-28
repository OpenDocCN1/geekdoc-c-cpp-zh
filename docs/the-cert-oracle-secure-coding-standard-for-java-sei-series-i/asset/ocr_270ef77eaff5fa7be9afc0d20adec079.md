```
```java
class ExceptionExample {
    public static void main(String[] args) throws FileNotFoundException {
      // Linux stores a user's home directory path in
      // the environment variable $HOME, Windows in %APPDATA%
      FileInputStream fis =
        new FileInputStream(System.getenv("APPDATA") + args[0]);
    }
}
```
```

When a requested file is absent, the FileInputStream constructor throws a FileNotFoundException, allowing an attacker to reconstruct the underlying file system by repeatedly passing fictitious path names to the program.

# ## Noncompliant Code Example (Wrapping and Rethrowing Sensitive Exception)

This noncompliant code example logs the exception and then wraps it in a more general exception before rethrowing it.

```
```java
try {
  FileInputStream fis =
    new FileInputStream(System.getenv("APPDATA") + args[0]);
} catch (FileNotFoundException e) {
  // Log the exception
  throw new IOException("Unable to retrieve file", e);
}
```
```

Even when the logged exception is not accessible to the user, the original exception is still informative and can be used by an attacker to discover sensitive information about the file system layout.

Note that this example also violates rule FIO04-J, as it fails to close the input stream in a finally block. Subsequent code examples also omit this finally block for brevity.

# ## Noncompliant Code Example (Sanitized Exception)

This noncompliant code example logs the exception and throws a custom exception that does not wrap the FileNotFoundException.