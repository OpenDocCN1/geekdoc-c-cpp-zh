```
}
Next, sort street_no ascending
return rhs.street_no <=> street_no;
}
The default should be good enough here
bool operator==(const Address&) const = default;
};
```

Thanks to the availability of the spaceship operator in the STL containers, we can invoke them for `std::string` A. By combining it with C++17 if-with-init, we can declare the comparison result in the head of the `if` head and directly use it as the `if`-condition. In case the result is not equal, we have our ordering and return the former obtained value comp.

After we've done this for the two `std::string` members, we can sort the street name in ascending instead of descending order. As B shows, this is achieved by swapping the arguments to `<=>`. You can further see that the spaceship operator is also defined for built-in types.

This is one case where it is okay to default `operator==` C, as it does not depend on the order criteria we changed.

# ## 6.9 Spaceship-operation interaction with existing code

Suppose you have a legacy struct from pre-C++20 times. It consists of some members and the equality and less-than operators. Such a struct may look like this:

```
struct Legacy {
int a;
These define a weak order
bool operator==(const Legacy&) const;
bool operator<(const Legacy&) const;
};
```