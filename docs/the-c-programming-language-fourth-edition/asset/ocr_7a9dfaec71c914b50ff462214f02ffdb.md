```
basic_ostream<C,Tr>& basic_ostream<C,Tr>::operator<<(double d)
{
	sentry guard(*this); // see §38.4.1

	if (!guard) return *this;

	try {
		if (use_facet<num_put<C,Tr>>(*getloc()).put(*this,
			*this,this->fill(),d).failed()) setstate(badbit);
	}
```

1132 Locales
Chapter
39

```
catch (...) {
	handle_ioexception(*this);
}

return *this;
}
```

A lot is going on here. The sentry ensures that all prefix and suffix operations are performed (§38.4.1). We get the ostream's locale by calling its member function getloc() (§38.4.5.1). We extract num_put from that locale using use_facet (§39.3.1). That done, we call the appropriate put() function to do the real work. An ostreambuf_iterator can be constructed from an ostream (§38.6.3), and an ostream can be implicitly converted to its base class ios_base (§38.4.4), so the first two arguments to put() are easily supplied.