```
string lastname() const {
    return lname;
}
long number() const {
    return no;
};
friend ostream& operator << (ostream& strm, const Customer& c) {
    return strm << "[" << c.fname << "," << c.lname << ","
                << c.no << "]";
};
};
```

```
int main()
{
    // lambda for user-defined hash function
    auto hash = [] (const Customer& c) {
        return hash_val(c.firstname(), c.lastname(), c.number());
    };

    // lambda for user-defined equality criterion
    auto eq = [] (const Customer& c1, Customer& c2) {
        return c1.number() == c2.number();
    };

    // create unordered set with user-defined behavior
    unordered_set<Customer,
                  decltype(hash), decltype(eq)> custset(10, hash, eq);
    custset.insert(Customer("nico", "josuttis", 42));
    PRINT_ELEMENTS(custset);
}
```

Note that you have to use decltype to yield the type of the lambda to be able to pass it template argument to the declaration of the unordered container. The reason is that for lambdas, no default constructor and assignment operator are defined. Therefore, you also have to pass the lambdas to the constructor. This is possible only as second and third arguments. Thus, you have to specify the initial bucket size 10 in this case.

# Example of Using the Bucket Interface

The following example demonstrates an application of the bucket interface provided to inspect the internal state of an unordered container (see Section 7.9.4, page 374). In printHashTableState(), the whole state, including the detailed layout of an unordered container, is printed: