a company name used where a terse representation is needed. Similarly we can keep the company's ticker symbol together with its share price, e.g., ("AA",34.69). Finally, for those of us who don't regularly deal with the U.S. stock market, we can keep the company's ticker symbol together with the company name, e.g., ("AA","Alcoa Inc."); that is, we could keep three maps of corresponding values.

First we make the (symbol,price) map:

```
map<string,double> dow_price;
// Dow Jones Industrial index (symbol,price);
// for up-to-date quotes see www.djindexes.com
dow_price["MMM"] = 81.86;
dow_price["AA"] = 34.69;
dow_price["MO"] = 54.45;
// ...
```

The (symbol,weight) map:

```
map<string,double> dow_weight; // Dow (symbol,weight)
dow_weight.insert(make_pair("MMM", 5.8549));
dow_weight.insert(make_pair("AA",2.4808));
dow_weight.insert(make_pair("MO",3.8940));
// ...
```

We used insert() and make_pair() to show that the elements of a map really are pairs. The example also illustrates the value of notation; we find the subscript notation easier to read – and less important – easier to write.

The (symbol,name) map:

```
map<string,string> dow_name; // Dow (symbol,name)
dow_name["MMM"] = "3M Co.";
dow_name["AA"] = "Alcoa Inc.";
dow_name["MO"] = "Altria Group Inc.";
// ...
```

Given those maps, we can conveniently extract all kinds of information. For example:

```
double alcoa_price = dow_price["AAA"]; // read values from a map
double boeing_price = dow_price["BA"];
if (dow_price.find("INT'C") != dow_price.end()) // find an entry in a map
    cout << "Intel is in the Dow\n";
```