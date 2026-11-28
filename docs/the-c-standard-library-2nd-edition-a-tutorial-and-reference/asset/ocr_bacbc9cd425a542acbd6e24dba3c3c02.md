The program has the following output:

```
11 12 13 14 15 16 17 18 19
22 23 24 25 26 27 28 29 30
```

As you can see, you have to declare the elem to be a reference in order to modify it and define a capture, such as [=], to be able to add a copy of the first element:

```
for_each (coll.begin(), coll.end(),        // range
          [=](int& elem){                // operation
              elem += *coll.begin();
          });
```

If instead you passed a reference to the first element with the second call of for_each():

```
for_each (coll.begin(), coll.end(),        // range
          [&](int& elem){                // operation
              elem += *coll.begin();
          });
```

the value to add would change while the elements are processed, which would result in the following output:

```
11 12 13 14 15 16 17 18 19
22 34 35 36 37 38 39 40 41
```

You could also define an ordinary function object:

```
// function object that adds the value with which it is initialized
template <typename T>
class AddValue {
  private:
    T theValue;          // value to add
  public:
    // constructor initializes the value to add
    AddValue (const T& v) : theValue(v) {
    }

    // the function call for the element adds the value
    void operator() (T& elem) const {
        elem += theValue;
    }
};
```

and pass it to for_each():

```
for_each (coll.begin(), coll.end(),        // range
          AddValue<int>(10));              // operation
...
for_each (coll.begin(), coll.end(),        // range
          AddValue<int>(*coll.begin()));   // operation
```