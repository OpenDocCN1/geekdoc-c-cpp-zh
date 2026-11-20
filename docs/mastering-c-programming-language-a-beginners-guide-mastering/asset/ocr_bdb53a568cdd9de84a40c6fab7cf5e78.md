context. In the parsed format string, ptr() will point to one of the following positions:

+   - ? preceding format-spec for the current argument
+   - ' if no format-spec is present.

The format value function should read format-spec, format the argument, and advance ctx. ptr() to " , which terminates the current argument's replacement field.

# ERROR REPORTING

```
class format_error : public runtime_error
{
public:
    explicit format_error(const string&
    what_arg);
    explicit format_error(const char*
    what_arg);
};
```

The class format_error specifies the kind of objects thrown as exceptions when the formatting library encounters an error.

In this chapter, we have learned how to convert data between numeric and string types, the limits and other properties of numeric types, and how to create cooked and raw user-defined literals. We also learnt how to develop a library of string helpers and what std::format is for formatting text.