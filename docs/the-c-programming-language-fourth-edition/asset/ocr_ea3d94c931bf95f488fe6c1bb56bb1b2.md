```
};
```

The Address constructor might be defined like this:

# Section 8.2.3 Structures and Classes

```
Address::Address(const string& n, int nu, const string& s, const string& t, const string& st, int z)
// validate postal code
:name{n},
number{nu},
street{s},
town{t}
{
if (st.size()!=2)
error("State abbreviation should be two characters")
state = {st[0],st[1]};
// store postal code as characters
ostringstream ost;
// an output string stream; see §38.4.2
ost << z;
// extract characters from int
```