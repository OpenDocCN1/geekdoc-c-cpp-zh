If the values of `s` and `v` were genuinely undefined, `s` and `v` would have no notion of how many elements they contained or (using the common implementation techniques; see Chapter 17) where those elements were supposed to be stored. The results would be use of random addresses – and that can lead to the worst kind of errors. Basically, without a constructor, we cannot establish an invariant – we cannot ensure that the values in those variables are valid (§8.4.3). We must insist that such variables are initialized. We could insist on an initializer and then write

```
string s2 = "";
vector<string> v2 {};
```

That's not particularly pretty and a bit verbose. However, “empty” is a reasonable and useful default for `string` and `vector`, so the standard provides it.

However, for many types, it is not easy to find a reasonable notation for a default value. For many types, it is better to define a constructor that gives meaning to the creation of an object without an explicit initializer.

There isn't an obvious default value for dates. That's why we haven't defined a default constructor for `Date` so far, but let's provide one (just to show we can). We have to pick a default date. The first date of the 21st century might be a reasonable choice:

```
class Date {
public:
    Date() :y{Year(2001)}, m{Month::jan}, d{1} // default constructor (takes no arguments)
    { ... }
    // ...
}
```

Now we can write:

```
Date d; // d = {Year(2001),Month::jan,1}
```

Instead of placing the default values for members in the constructor, we could place them on the members themselves:

```
class Date {
public:
    // ...
    Date() {}
    Date(Year y, Month m, int d);
    Date(Year y); // January 1 of year y
    // ...
    bool is_valid();
private:
    Year y {2001};
    Month m {Month::jan};
    int d = 1;
};
```

That way, the default values are available to every constructor. For example: