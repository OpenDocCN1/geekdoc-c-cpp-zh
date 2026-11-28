When defensive copying is necessary, make the defensive copies *before* argument validation, and validate the copies rather than the original arguments. See rule SER06-J for additional information.

# Noncompliant Code Example

In this noncompliant code example, setState() and useState() fail to validate their arguments. A malicious caller could pass an invalid state to the library, consequently corrupting the library and exposing a vulnerability.

```
private Object myState = null;

// Sets some internal state in the library
void setState(Object state) {
  myState = state;
}

// Performs some action using the file passed earlier
void useState() {
  // Perform some action here
}
```

Such vulnerabilities are particularly severe when the internal state contains or refers to sensitive or system-critical data.

# Compliant Solution

This compliant solution both validates the method arguments and verifies the internal state before use. This promotes consistency in program execution and reduces the potential for vulnerabilities.

```
private Object myState = null;

// Sets some internal state in the library
void setState(Object state) {
  if (state == null) {
    } // Handle null state
  }

  // Defensive copy here when state is mutable
  if (isInvalidState(state)) {
    } // Handle invalid state
  }
```