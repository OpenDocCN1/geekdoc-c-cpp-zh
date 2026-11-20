```
private:
    int pri_val,
};
```

```
void Accesser::private_accesser() {
    PriHold ph(10);
    std::cout << ph.pri_val << std::endl;
}
```

# Friend Class

It is possible to declare a whole class as a friend. A buddy class declaration indicates that every member of the friend has access to the declaring class's secret and protected members:

```
class Access {
public:
    void private_accesser1();
    void private_accesser2();
};
```

```
class PriHold {
public:
    PriHold(int val) : private_value(val) {}
    friend class Access;
private:
    int pri_val;
};
```

```
void Accesser::private_accesser1() {
    PrivateHolder ph(20);
    // OK.
    std::cout << ph.pri_val << std::endl;
}
```