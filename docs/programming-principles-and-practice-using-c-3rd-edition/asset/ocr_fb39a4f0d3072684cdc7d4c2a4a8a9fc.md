doesn't assign a brand-new value to m; it simply adds data from Readings to m. Thus, the repeated is>>m would have kept adding to our one and only m. Oops! Each new month would have gotten all the readings from all previous months of that year. We need a brand-new, clean Month to read into each time we do is>>m. The easiest way to do that was to put the definition of m inside the loop so that it would be initialized each time around. The alternatives would have been for operators>>(istream& is, Month& m) to assign an empty Month to m before reading into it, or for the loop to do that:

```
for (Month m; is >> m;) {
    y.month[m.month()] = m;
    m = Month{}; // "reinitialize" m
}
```

Let's try to use it:

```
// open an input file:
cout << "Please enter input file name\n";
string iname;
cin >> iname;
ifstream ifs {iname};
if (!ifs) error("can't open input file",iname);

ifs.exceptions(ifs.exceptions()|ios::badbit); // throw for bad()
```

```
// open an output file:
cout << "Please enter output file name\n";
string oname;
cin >> oname;
ofstream ofs {oname};
if (!ofs) error("can't open output file",oname);
```

```
// read an arbitrary number of years:
vector<Year> ys;
while (true) {
    Year y; // get a freshly initialized Year each time around
    if (!(ifs>>y)) break;
    ys.push_back(y);
}
```

```
cout << "<read> " << ys.size() << " years of readings\n";
```

```
for (Year& y : ys)
    print_year(ofs,y);
```

We leave print_year() as an exercise.