Here, loc1 is a copy of the POSIX locale modified to use loc’s monetary facets (§39.4.3). Similarly, loc2 is a copy of the C locale modified to use a My_money_io (§39.4.3.1). The resulting locales can be represented like this:

![](bbox=[0.05, 0.18, 0.95, 0.52])

If a Facet+ argument (here, My_money_io) is nullptr, the resulting locale is simply a copy of the locale argument.

In a construction locale(loc,f), the f argument must identify a specific facet type. A plain facet+ is not sufficient. For example:

```
```c++
void f(const locale::facet* mio1, const money_put<char>* mio2)
{
	locale loc3 = locale(locale::classic(), mio1);  // error: type of facet not known
	locale loc4 = locale(locale::classic(), mio2);  // OK: type of facet known (moneyput<char>)
// ...
}
```

```

The locale uses the type of the Facet+ argument to determine the type of the facet at compile time. Specifically, the implementation of locale uses a facet’s identifying type, facet::id (§39.3), to find that facet in the locale (§39.3.1). The constructor

```
```c++
template<class Facet> locale(const locale& x, Facet* f);
```

```

is the only mechanism offered within the language for the programmer to supply a facet to be used through a locale. Other locales are supplied by implementers as named locales (§39.2.1). Named locales can be retrieved from the program’s execution environment. A programmer who understands the implementation-specific mechanism used for that might be able to add new locales.

The set of constructors for locale is designed so that the type of every facet is known either from type deduction (of the Facet template parameter) or because it came from another locale (that knew its type). Specifying a category argument specifies the type of facets indirectly, because the locale knows the type of the facets in the categories. This implies that the locale class can (and does) keep track of the types of facets so that it can manipulate them with minimal overhead.