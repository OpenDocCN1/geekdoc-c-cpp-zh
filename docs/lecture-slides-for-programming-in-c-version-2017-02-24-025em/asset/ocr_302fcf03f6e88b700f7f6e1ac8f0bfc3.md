+   member function whose definition is provided in body of class is automatically **inline**

+   two code examples below are exactly equivalent:

```
```cpp
class MyInteger {
public:
    // Set the value of the integer and return the old value.
    int setValue(int newValue) {
        int oldValue = value;
        value = newValue;
        return oldValue;
    }

private:
    int value;
};
```
```

```
```cpp
class MyInteger {
public:
    // Set the value of the integer and return the old value.
    int setValue(int newValue);

private:
    int value;
};

inline int MyInteger::setValue(int newValue) {
    int oldValue = value;
    value = newValue;
    return oldValue;
}
```
```