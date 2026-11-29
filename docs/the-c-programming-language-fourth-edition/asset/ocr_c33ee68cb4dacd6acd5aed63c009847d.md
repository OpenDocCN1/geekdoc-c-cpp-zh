or graphically:

+   Parser (user interface)

+   Parser_impl (implementer interface)

+   Driver code

+   Parser code

For larger programs, I lean toward introducing _impl interfaces.

The interface offered to implementers is larger than the interface offered to users. Had this interface been for a realistically sized module in a real system, it would change more often than the interface seen by users. It is important that the users of a module (in this case, Driver using Parser) ptg10564057

be insulated from such changes.

# 14.4 Composition Using

# Namespaces

In larger programs, we tend to use many namespaces. This section examines technical aspects of composing code out of namespaces.

# 14.4.1 Convenience vs. Safety

A using-declaration adds a name to a local scope. A using-directive does not; it simply renders names accessible in the scope in which they were declared. For example:

```
namespace X {
int i, j, k;
}
```