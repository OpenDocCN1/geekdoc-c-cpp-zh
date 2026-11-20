```
class Widget {
public:
    int setValue(int newValue) { // member function
        int oldValue = value; // save old value
        value = newValue; // change value to new value
        return oldValue; // return old value
    }

private:
    friend void wasteTime();
    void doNothing() {}
    int value; // data member
};

void wasteTime() {
    Widget x;
    x.doNothing(); // OK: friend
    x.value = 5; // OK: friend
}

void func() {
    Widget x; // x is object of type Widget
    x.setValue(5); // call Widget's setValue member
    // sets x.value to 5
    x.value = 5; // ERROR: value is private
    x.doNothing(); // ERROR: doNothing is private
}
```