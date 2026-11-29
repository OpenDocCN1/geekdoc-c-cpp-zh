```
catch(...) {
 // ... do nothing ...
 }
 throw;
 // re-throw
 }
 s.setstate(ios_base::badbit);
 }
```

The try-block is needed because setstate() might throw basic_ios::failure (§38.3, §38.4.5.1). However, if badbit is set in the exception state, operator<<() must re-throw the exception that caused handle_ioexception() to be called (rather than simply throwing basic_ios::failure).

The << for a built-in type, such as double, must be implemented by writing directly to a stream buffer. When writing a << for a user-defined type, we can often avoid the resulting complexity by expressing the output of the user-defined type in terms of output of existing types (§39.3.2).

# Section 39.4.2.3

# Numeric Input

1133

# 39.4.2.3 Numeric Input

When reading from a stream buffer (§38.6), an istream relies on the num_get facet: num_get<In= istreambuf_iterator<C>> facet (§iso.22.4.2.1) Read [b:e) into v, using formatting rules from s, reporting errors by setting r In get(In b, In e, ios_base& s, ios_base::iostate& r, bool& v) const; In