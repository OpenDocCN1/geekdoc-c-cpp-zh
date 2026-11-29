efficiency. This allows someone using a **locale** to call virtual functions of a **facet** and to cache the values returned. For example, an **istream** can know what character is used to represent the decimal point and how **true** is represented without calling **decimal_point()** each time it reads a number and **truename()** each time it reads to a **bool** (§39.4.2). Only a call of **imbue()** for the stream (§38.4.5.1) can cause such calls to return a different value.

# 39.2.2 Comparing strings

Comparing two **strings** according to a **locale** is possibly the most common use of a **locale** outside I/O. Consequently, this operation is provided directly by **locale** so that users don’t hav e to build their own comparison function from the **collate** facet (§39.4.1). This **string** comparison function is defined as **locale**’s **operator()()**. For example:

```
void user(const string s1, const string s2, const locale& my_locale)
{
if (my_locale(s,s2)) {
// is s<s2 according to my_locale?
// ...
}
}
```

Having the comparison function as the () operator makes it directly useful as a predicate ($4.5.4).

For example:

```
void f(vector<string>& v, const locale& my_locale)
{
```