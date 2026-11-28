```
public class Operation {
    public static void doOperation(String some_file) {
        // ... code to catch or set character encoding ...
        try ( // try-with-resources
        BufferedReader reader =
            new BufferedReader(new FileReader(some_file))) {
            // do operations
        } catch (IOException ex) {
            System.err.println("thrown exception: " + ex.toString());
            Throwable[] suppressed = ex.getSuppressed();
            for (int i = 0; i < suppressed.length; i++) {
                System.err.println("suppressed exception: "
                    + suppressed[i].toString());
            }
        }
        // Forward to handler
    }

    public static void main(String[] args) {
        if (args.length < 1) {
            System.out.println("Please supply a path as an argument");
            return;
        }
        doOperation(args[0]);
    }
}
```

When an IOException occurs in the try block of the doOperation() method, it is caught by the catch block and printed as the thrown exception. This includes exceptions that occur while creating the BufferedReader. When an IOException occurs while closing the reader, that exception is also caught by the catch block and printed as the thrown exception. If both the try block and closing the reader throw an IOException, the catch clause catches both exceptions and prints the try block exception as the thrown exception. The close exception is suppressed and printed as the suppressed exception. In all cases the reader is safely closed.

# Risk Assessment

Failure to handle an exception in a finally block may have unexpected results.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ERRO5-J | low | unlikely | medium | P2 | L3 |