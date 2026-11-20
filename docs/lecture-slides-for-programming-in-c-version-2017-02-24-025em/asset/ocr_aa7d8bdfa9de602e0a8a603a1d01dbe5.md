# Proxy Class Example

```
#include <iostream>
#include <utility>

class BoolVector;

class Proxy {
public:
    Proxy() = default;
    Proxy& operator=(const Proxy&) = default;
    operator bool() const;
    void operator=(bool b);

private:
    friend class BoolVector;
    Proxy(const Proxy&) = default;
    Proxy(BoolVector* v, int i) : v_(v), i_(i) {}
    BoolVector* v_;
    int i_;
};

class BoolVector {
public:
    BoolVector(int n) : n_(n), d_(new unsigned char[(n + 7) / 8]) {
        std::fill_n(d_, (n + 7) / 8, 0);
    }
    ~BoolVector() { delete [] d_; }
    int size() const { return n_; }
    bool operator[](int i) const { return getElem(i); }
    Proxy operator[](int i) { return Proxy(this, i); }

private:
    friend class Proxy;
    bool getElem(int i) const { return (d_[i / 8] >> (i % 8)) & 1; }
    void setElem(int i, bool b) {
        (d_[i / 8] &= ~(1 << (i % 8))) |= (b << (i % 8));
    }

    int n_;
    unsigned char* d_;
};

inline void Proxy::operator=(bool b) { v_->setElem(i_, b); }
inline Proxy::operator bool() const { return v_->getElem(i_); }
```