The `locale::id` member type is used by `locale` to identify **facet** types (§39.3).

There is no way of modifying a `locale`. Instead, the `locale` operations provide ways of making new **locales** from existing ones. The fact that a `locale` is immutable after it has been created is essential for run-time efficiency. This allows someone using a `locale` to call virtual functions of a **facet** and to cache the values returned. For example, an `istream` can know what character is used to represent the decimal point and how `true` is represented without calling `decimal_point()` each time it reads a number and `truename()` each time it reads to a **bool** (§39.4.2). Only a call of `imbue()` for the stream (§38.4.5.1) can cause such calls to return a different value.

# 39.2.2 Comparing strings

Comparing two **strings** according to a `locale` is possibly the most common use of a `locale` outside I/O. Consequently, this operation is provided directly by `locale` so that users don't have to build their own comparison function from the `collate` facet (§39.4.1). This **string** comparison function is defined as `locale`'s **operator**(). For example:

```
```
void user(const string s1, const string s2, const locale& my_locale)
{
    if (my_locale(s,s2)) {     // Is s<s2 according to my_locale?
        // ...
    }
}
```
```

Having the comparison function as the `()` operator makes it directly useful as a **predicate** (§4.5.4). For example:

```
```
void f(vector<string>& v, const locale& my_locale)
{
    sort(v.begin(),v.end());            // sort using < to compare elements
    // ...
    sort(v.begin(),v.end(),my_locale);  // sort according to the rules of my_locale
    // ...
}
```
```

By default, the standard-library **sort**() uses `<` for the numerical value of the implementation character set to determine collation order (§32.6, §31.2.2.1).

# 39.3  Class facet

A `locale` is a collection of **facets**. A **facet** represents one specific cultural aspect, such as how a number is represented on output (`num_put`), how a date is read from input (`time_get`), and how characters are stored in a file (`codecvt`). The standard-library **facets** are listed in §39.4.

A user can define new **facets**, such as a **facet** determining how the names of the seasons are printed (§39.3.2).

A **facet** is represented in a program as an object of a class derived from `std::locale::facet`. Like all other `locale` facilities, **facet** is found in `<locale>`: