```
```cpp
#include <iostream>
#include <vector>

class Sequence {
public:
    Sequence(std::initializer_list<int> list) {
        for (std::initializer_list<int>::const_iterator i =
             list.begin(); i != list.end(); ++i)
            elements_.push_back(*i);
    }
    void print() const {
        for (std::vector<int>::const_iterator i =
             elements_.begin(); i != elements_.end(); ++i)
            std::cout << *i << '\n';
    }
private:
    std::vector<int> elements_;
};

int main() {
    Sequence seq = {1, 2, 3, 4, 5, 6};
    seq.print();
}
```
```