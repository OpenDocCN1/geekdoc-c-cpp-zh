I took care not to modify the target of the `>>` unless the read operation succeeded. Unfortunately, that cannot be guaranteed for all input operations.

Exceptions enabled for the `iostream` will be thrown by `setstate()` in case of error (\S38.3).

By defining a `numpunct`, such as `My_punct` from \S39.4.2.1, we can read using nonstandard punctuation. For example:

```
```cpp
void f() 
{
    cout << "style A: "
        int i1;
        double d1;
        cin >> i1 >> d1;          // read using standard "12345678" format
    
    locale loc(locale::classic(),new My_punct());
    cin.imbuf(loc);
    cout << "style B: "
        int i2;
        double d2;
        cin >> i1 >> d2;          // read using the "12_345_678" format
}
```
```

If we want to read really unusual numeric formats, we have to override `do_get()`. For example, we might define a `num_get` that reads Roman numerals, such as `XXI` and `MM`.

# 39.4.3 Money Formatting

The formatting of monetary amounts is technically similar to the formatting of “plain” numbers (\S39.4.2). However, the presentation of monetary amounts is even more sensitive to cultural differences. For example, a negative amount (a loss, a debit), such as -\$1.25, should in some contexts be presented as a (positive) number in parentheses: (\$1.25). Similarly, color is in some contexts used to ease the recognition of negative amounts.

There is no standard “money type.” Instead, the money facets are meant to be used explicitly for numeric values that the programmer knows to represent monetary amounts. For example:

```
```cpp
struct Money {                 // simple type to hold a monetary amount
    using Value = long long;   // for currencies that have suffered inflation
      Value amount;
};

// ...

void f(long int i)
{
    cout << "value= " << i << " amount= " << Money{i} << "\n";
}
```
```

The task of the monetary facets is to make it reasonably easy to write an output operator for Money so that the amount is printed according to local convention (see \S39.4.3.2). The output would vary depending on cout's locale. Possible outputs are: