```
{
int h {s[0]};
for (int i {1}; i!=s.size(); i++) h ^= s[i]>>1;
// unchecked access to s
return h;
}
```

Here, using the checked at() would be redundant because we correctly access s only from 0 to s.size()-1.

We can use at() where we see a possibility of mistakes. For example: void print_in_order(const String& s,const vector<int>& index)

```
{
for (x : index) cout << s.at(x) << '\n';
}
```

Unfortunately, assuming that people will use at() consistently where mistakes can be made is overly optimistic, so some implementations of std::string (from which the []/at() convention is borrowed) also check []. I personally prefer a checked [] at least during development. However, for serious string manipulation tasks, a range check on each character access could impose quite noticeable overhead.

I provide const and non-const versions of the access functions to allow them to be used for const as well as other objects.

# 19.3.3 Representation

The representation for String was chosen to meet three goals:

+   •