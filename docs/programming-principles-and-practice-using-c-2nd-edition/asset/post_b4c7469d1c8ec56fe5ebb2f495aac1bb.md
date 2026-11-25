
for those of us who don't regularly deal with the U.S. stock market, we can keep the company's ticker symbol together with the company name, e.g., "AA":Alcoa Inc., that is, we could keep three maps of corresponding values.

First we make the (symbol,price) map:

```
map<string,double> dow_price = {  // Dow Jones industrial index <symbol,price>:
    // for up-to-date quotes see
    // www.djindexes.com
    {"MMM",81.86},
    {"AA",34.69},
    {"MO",54.45},
    // ...
};
```

The (symbol,weight) map:

```
map<string,double> dow_weight = {  // Dow (symbol,weight)
    {"MMM", 5.8549},
    {"AA",2.4808},
    {"MO",3.8940},
    // ...
};
```

The (symbol,name) map:

```
map<string,string> dow_name = {  // Dow (symbol,name)
    {"MMM","3M Co."},
    {"AA", "Alcoa Inc."},
    {"MO", "Altria Group Inc."},
    // ...
};
```

Given those maps, we can conveniently extract all kinds of information. For example:

```
double alcoa_price = dow_price["AA"];  // read values from a map
double boeing_price = dow_price["BA"];
if (dow_price.find("INTC") != dow_price.end())  // find an entry in a map
    cout << "Intel is in the Dow\n";
```

Iterating through a map is easy. We just have to remember that the key is called first and the value is called second:

```
// write price for each company in the Dow index:
for (const auto& p : dow_price) {
    const string& symbol = p.first;      // the "ticker" symbol
    cout << symbol << " = "
         << p.second << "\n"
         << dow_name[symbol] << "\n";
}
```

We can even do some computation directly using maps. In particular, we can calculate the index, just as we did in §21.5.3. We have to extract share values and weights from their respective maps and multiply them. We can easily write a function for doing that for any two map<string,double>:

```
double weighted_value(
    const pair<string,double>& a,
    const pair<string,double>& b
) // extract values and multiply
{
    return a.second * b.second;
}
```

Now we just plug that function into the generalized version of inner_product() and we have the value of our index:

```
double dow_index =
    inner_product(dow_price.begin(), dow_price.end(), // all companies
                  dow_weight.begin(),                 // their weights
                  0.0,                                // initial value
                  plus<double>(),                     // add as usual
                  weighted_value);                    // extract values and weights
        // and multiply
```

Why might someone keep such data in maps rather than vectors? We used a map to make the association between the different values explicit. That's one common reason. Another is that a map keeps its elements in the order defined by its key. When we iterated through dow above, we output the symbols in alphabetical order; had we used a vector we would have had to sort. The most common reason to use a map is simply that we want to look up values based on the key. For large sequences, finding something using find() is far slower than looking it up in a sorted structure, such as a map.

## 21.6.4 unordered_map

To find an element in a vector, find() needs to examine all the elements from the beginning to the element with the right value or to the end. On average, the cost is proportional to the length of the vector (N); we call that cost O(N).

To find an element in a map, the subscript operator needs to examine all the elements of the tree from the root to the element with the right value or to a leaf. On average the cost is proportional to the depth of the tree. A balanced binary tree holding N elements has a maximum depth of log2(N); the cost is O(log2(N)). O(log2(N)) – that is, cost proportional to log2(N) – is actually pretty good compared to O(N):

| N | 15 | 128 | 1023 | 16,383 |
|---|---|---|---|---|
| log2(N) | 4 | 7 | 10 | 14 |

The actual cost will depend on how soon in our search we find our values and how expensive comparisons and iterations are. It is usually somewhat more expensive to chase pointers (as the map lookup does) than to increment a pointer (as find() does in a vector).

For some types, notably integers and character strings, we can do even better than a map’s tree search. We will not go into details, but the idea is that given a key, we compute an index into a vector. That index is called a hash value and a container that uses this technique is typically called a hash table. The number of possible keys is far larger than the number of slots in the hash table. For example, we often use a hash function to map from the billions of possible strings into an index for a vector with 1000 elements. This can be tricky, but it can be handled well and is especially useful for implementing large maps. The main virtue of a hash table is that on average the cost of a lookup is (near) constant and independent of the number of elements in the table, that is, O(1). Obviously, that can be a significant advantage for large maps, say a map of 500,000 web addresses. For more information about hash lookup, you can look at the documentation for unordered_map (available on the web) or just about any basic text on data structures (look for “hash table” and “hashing”).

We can illustrate lookup in an (unsorted) vector, a balanced binary tree, and a hash table graphically like this:

- Lookup in unsorted vector:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_819_0.png)

- Lookup in map (balanced binary tree):

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_819_1.png)

- Lookup in unordered_map (hash table):

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_819_2.png)

The STL unordered_map is implemented using a hash table, just as the STL map is implemented using a balanced binary tree, and an STL vector is implemented using an array. Part of the utility of the STL is to fit all of these ways of storing and accessing data into a common framework together for algorithms. The rule of thumb is:

- Use vector unless you have a good reason not to.

- Use map if you need to look up based on a value (and if your key type has a reasonable and efficient less-than operation).

- Use unordered_map if you need to do a lot of lookup in a large map and you don't need an ordered traversal (and if you can find a good hash function for your key type).

Here, we will not describe unordered_map in any detail. You can use an unordered_map with a key of type string or int exactly like a map, except that when you iterate over the elements, the elements will not be ordered. For example, we could rewrite part of the Dow Jones example from §21.6.3 like this:

```
unordered_map<string, double> dow_price;

for (const auto& p : dow_price) {
    const string& symbol = p.first;    // the "ticker" symbol
    cout << symbol << "\t"
         << p.second << "\n";
    cout << dow_name[symbol] << "\n";
}
```

Lookup in dow might now be faster. However, that would not be significant because there are only 30 companies in that index. Had we been keeping the prices of all the companies on the New York Stock Exchange, we might have noticed a performance difference. We will, however, notice a logical difference: the output from the iteration will now not be in alphabetic order.

The unordered maps are new in the context of the C++ standard and not yet quite “first-class members,” as they are defined in a Technical Report rather than in the standard proper. They are widely available, though, and where they are not you can often find their ancestors, called something like hash_map.

### TRY THIS

Write a small program using #include<unordered_map>. If that doesn’t work, unordered_map wasn’t shipped with your C++ implementation. If your C++ implementation doesn’t provide unordered_map, you have to download one of the available implementations (e.g., see www.boost.org).

## 21.6.5 set

We can think of a set as a map where we are not interested in the values, or rather as a map without values. We can visualize a set node like this:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_820_0.png)
