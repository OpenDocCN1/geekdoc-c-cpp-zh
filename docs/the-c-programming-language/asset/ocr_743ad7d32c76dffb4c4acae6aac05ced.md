```
// use the default locale (no Season_io facet) implies integer I/O:
cin >> x;
cout << x << endl;

locale loc(locale(),new US_season_io());
cout.imbue(loc);        // use locale with Season_io facet
cin.imbue(loc);         // use locale with Season_io facet

cin >> x;
cout << x << endl;

}
```

Given the input

```
2
summer
```

this program responds:

```
2
summer
```

To get this, we must derive a class US_season_io from Season_io, and define an appropriate string representation of the seasons:

```
class US_season_io : public Season_io {
    static const string seasons[];
public:
    const string& to_str(Season) const;
    bool from_str(const string&, Season&) const;

    // note: no US_season_io::id
};
```

```
const string US_season_io::seasons[] = {
    "spring",
    "summer",
    "fall",
    "winter"
};
```

Then, we override the Season_io functions that convert between the string representation and the enumerators:

```
const string& US_season_io::to_str(Season x) const
{
    if (x<spring || Winter<x) {
        static const string ss = "no\-such\-season";
        return ss;
    }
    return seasons[x];
}
```