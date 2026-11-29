A call get(cat,set,id,"foo") looks for a message identified by (set,id) in the catalog cat. If a string is found, get() returns that string; otherwise, get() returns the default string (here, string("foo")).

Here is an example of a messages facet for an implementation in which a message catalog is a vector of sets of "messages" and a "message" is a string:

```
ptg10564057

struct Set {
vector<string> msgs;
};

struct Cat {
vector<Set> sets;
};

class My_messages : public messages<char> {
vector<Cat>& catalogs;

public:

explicit My_messages(siz e_t = 0) : catalogs{new vector<Cat>} { }

catalog do_open(const string& s, const locale& loc) const; // open
catalog s string do_get(catalog cat, int s, int m, const string&) const; // get message (s,m) in cat
```

# Section 39.4.7

# Messages