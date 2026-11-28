```
// ...
for (int n = count - 1; n > 0; n--) { // Free the memory
    vector.removeElementAt(n);
}
}

public static void main(String[] args) throws IOException {
    Leak le = new Leak();
    int i = 1;
    while (true) {
        System.out.println("Iteration: " + i);
        le.useVector(1);
        i++;
    }
}

```

# Compliant Solution (=>)

This compliant solution corrects the mistake by changing the loop condition to n >= 0.

```
public void useVector(int count) {
    for (int n = 0; n < count; n++) {
        vector.add(Integer.toString(n));
    }
    // ...
    for (int n = count - 1; n >= 0; n--) {
        vector.removeElementAt(n);
    }
}
```

# Compliant Solution (clear())

Prefer the use of standard language semantics where possible. This compliant solution uses the vector.clear() method, which removes all elements.

```
public void useVector(int count) {
    for (int n = 0; n < count; n++) {
        vector.add(Integer.toString(n));
    }
    // ...
    vector.clear(); // Clear the vector
}
```