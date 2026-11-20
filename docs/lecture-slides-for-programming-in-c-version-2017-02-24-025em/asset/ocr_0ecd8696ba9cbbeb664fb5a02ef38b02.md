```
```cpp
class Counter {
public:
    Counter() : count_(0) {}
    int getCount() const {return count_;}
    Counter& operator++() { // prefix increment
        ++count_;
        return *this;
    }
    Counter operator++(int) { // postfix increment
        Counter old(*this);
        ++count_;
        return old;
    }
private:
    int count_; // counter value
};

int main() {
    Counter x;
    Counter y;
    y = ++x; // no temporaries, int increment, operator=
    y = x++; // 1 temporary, 1 named, 2 constructors,
             // 2 destructors, int increment, operator=
}
```
```