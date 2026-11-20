+   - member function has reference to object of class as implicit parameter (i.e., object pointed to by `this`)
+   - need way to indicate if member function can change value of object
+   - `const` member function cannot change value of object

```
class Counter {
public:
    int getCount() const
    {return count;} // count means this->count
    void setCount(int newCount)
    {count = newCount;} // count means this->count
    void incrementCount()
    {++count;} // count means this->count
private:
    int count; // counter value
};

void func() {
    Counter ctr;
    ctr.setCount(0);
    int count = ctr.getCount();
    const Counter& ctr2 = ctr;
    count = ctr2.getCount(); // getCount better be const!
}
```