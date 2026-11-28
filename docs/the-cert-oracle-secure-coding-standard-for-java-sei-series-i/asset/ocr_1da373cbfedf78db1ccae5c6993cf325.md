```
public final class BookWrapper {
private final Book book;
private final Object lock = new Object();

BookWrapper(Book book) {
this.book = book;
}

public void issue(int days) {
synchronized (lock) {
book.issue(days);
}
}

public Calendar getDueDate() {
synchronized (lock) {
return book.getDueDate();
}
}

public void renew() {
synchronized (lock) {
if (book.getDueDate().before(Calendar.getInstance())) {
throw new IllegalStateException("Book overdue");
} else {
book.issue(14); // Issue book for 14 days
}
}
}
}
```

The BookWrapper class's locking strategy is now independent of the locking policy of the Book instance.

# Noncompliant Code Example (Class Extension and Accessible Member Lock)

Goetz and colleagues describe the fragility of class extension for adding functionality to thread-safe classes [Goetz 2006a]:

Extension is more fragile than adding code directly to a class, because the implementation of the synchronization policy is now distributed over multiple, separately maintained source files. If the underlying class were to change its synchronization policy by choosing a different lock to guard its state variables, the subclass would subtly and silently break because it no longer used the right lock to control concurrent access to the base class's state.