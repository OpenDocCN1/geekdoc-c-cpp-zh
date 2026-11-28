FileInputStream for the sensitive password file to its caller. Because the method is public, it could be invoked by an untrusted caller.

```
public class PasswordManager {
    public static void changePassword() throws FileNotFoundException {
        FileInputStream fin = openPasswordFile();
        // test old password with password in file contents; change password
        // then close the password file
    }

    public static FileInputStream openPasswordFile()
        throws FileNotFoundException {
        final String password_file = "password";
        FileInputStream fin = null;
        try {
            fin = AccessController.doPrivileged(
                new PrivilegedExceptionAction<FileInputStream>() {
                    public FileInputStream run() throws FileNotFoundException {
                        // Sensitive action; can't be done outside privileged block
                        FileInputStream in = new FileInputStream(password_file);
                        return in;
                    }
                });
        } catch (PrivilegedActionException x) {
            Exception cause = x.getException();
            if (cause instanceof FileNotFoundException) {
                throw (FileNotFoundException) cause;
            } else {
                throw new Error("Unexpected exception type", cause);
            }
        }
        return fin;
    }
}
```

# Compliant Solution

In general, when any method containing a privileged block exposes a field (such as an object reference) beyond its own boundary, it becomes trivial for untrusted callers to exploit the program.

This compliant solution mitigates the vulnerability by declaring openPasswordFile() to be private. Consequently, an untrusted caller can call changePassword() but cannot directly invoke the openPasswordFile() method.