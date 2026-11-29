`sort(v.begin(),v.end(),collate_byname("da_DK")); // sort using character comparison from "da_DK"`

The idea is to pick a version of a standard `facet` from a named `locale` (§39.2.1) in the program's execution environment. This implies that `byname` constructors are very slow compared to constructors that do not need to consult the environment. It is almost always faster to construct a `locale` and then to access its `facets` than it is to use `byname` facets in many places in a program. Thus, reading a `facet` from the environment once and then using the copy in main memory repeatedly is usually a good idea. For example:

```
```c++
locale dk ("da_DK");						// read the Danish locale (including all of its facets) once
												// then use the dk locale and its facets as needed

void f(vector<string>& v, const locale& loc)
{
	const collate<char>& col (use_facet<collate<char>>(dk));
	const ctype<char>& ctyp (use_facet<ctyp<char>>(dk));
	locale dk1 (loc,&col);				// use Danish string comparison
	locale dk2 (dk1,&ctyp);				// use Danish character classification and string comparison
	sort(v.begin(),v.end(),dk2);
	// ...
}
```
```

This `dk2` locale will use Danish-style strings but will retain the default conventions for numbers.

The notion of categories gives a simpler way of manipulating standard `facets` in `locales`. For example, given the `dk` locale, we can construct a `locale` that reads and compares strings according to the rules of Danish (which has three more vowels than English) but that retains the syntax of numbers used in C++:

```
```c++
locale dk_us (locale::classic(),dk,collate<type>);		// Danish letters, American numbers
```
```

The presentations of individual standard `facets` contain more examples of `facet` use. In particular, the discussion of `collate` (§39.4.1) brings out much of the common structural aspects of `facets`. Standard `facets` often depend on each other. For example, `num_put` depends on `numpunct`. Only if you have a detailed knowledge of individual `facets` can you successfully mix and match `facets` or add new versions of the standard `facets`. In other words, beyond the simple operations (such as ` imbue()` for `iostreams` and using `collate` for `sort()`), the `locale` mechanisms are not meant to be directly used by novices. For an extensive discussion of locales, see [Langer, 2000].

The design of an individual `facet` is often messy. The reason is partially that facets have to reflect messy cultural conventions outside the control of the library designer, and partially that the C++ standard library-facilities have to remain largely compatible with what is offered by the C standard library and various platform-specific standards.

On the other hand, the framework provided by `locales` and `facets` is general and flexible. A `facet` can be designed to hold any data, and the `facet`'s operations can provide any desired operation based on that data. If the behavior of a new `facet` isn't overconstrained by convention, its design can be simple and clean (§39.3.2).