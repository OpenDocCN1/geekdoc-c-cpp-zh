```
}
catch (std::exception& e) {
cerr << e.what() << "\n";
}
}
```

# 13.5.1.1 noexcept Functions

Some functions don’t throw exceptions and some really shouldn’t. To indicate that, we can declare such a function noexcept. For example:

```
double compute(double) noexcept; // may not throw an exception
```

Now no exception will come out of compute().

Declaring a function noexcept can be most valuable for a programmer reasoning about a program and for a compiler optimizing a program. The programmer need not worry about providing try-clauses (for dealing with failures in a noexcept function) and an optimizer need not worry about control paths from exception handling.

However, noexcept is not completely checked by the compiler and linker. What happens if the programmer “lied” so that a noexcept function deliberately or accidentally threw an exception that wasn’t caught before leaving the noexcept function? Consider:

```
double compute(double x) noexcept;
{
string s = "Courtney and Anya";
```