```
char ch;
is >> ch;
if (ch != '(') {
    is.unget();
    is.clear(ios::failbit);
    return is;
}

string year_marker;
int yy;
is >> year_marker >> yy;
if (!(is || year_marker=="year")) error("bad start of year");
y.year = yy;

while (true) {
    Month m; // get a clean m each time around
    if (!(is >> m)) break;
    y.month[m.month] = m;
}

end_of_loop(is, ")", "bad end of year");
return is;
}
```

We would have preferred "boringly similar" to just "similar," but there is a significant difference. Have a look at the read loop. Did you expect something like the following?

```
Month m;
while (is >> m)
    y.month[m.month] = m;
```

You probably should have, because that's the way we have written all the read loops so far. That's actually what we first wrote, and it's wrong. The problem is that operator>>(istream& is, Month& m) doesn't assign a brand-new value to m; it simply adds data from Readings to m. Thus, the repeated is>>m would have kept adding to one and only m. Oops! Each new month would have gotten all the readings from all previous months of that year. We need a brand-new, clean Month to read into each time we do is>>m. The easiest way to do that was to put the definition of m inside the loop so that it would be initialized each time around. The alternatives would have been for operator>>(istream& is, Month& m) to assign an empty month to m before reading into it, or for the loop to do that: