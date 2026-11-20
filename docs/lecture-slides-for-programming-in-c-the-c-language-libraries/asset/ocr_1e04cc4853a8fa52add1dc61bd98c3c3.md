# Random-Access Iterator Example: Iterator Class Without Boost (2)

```
array_iter operator--(int) {
    array_iter old(*this);
    --ptr_;
    return old;
}

array_iter& operator+=(difference_type n) {
    ptr_ += n;
    return *this;
}

array_iter& operator-=(difference_type n) {
    ptr_ -= n;
    return *this;
}

reference& operator[](difference_type n) const {return ptr_[n];}
array_iter operator+(difference_type n) const
{return array_iter(ptr_ + n);}
difference_type operator-(const array_iter& other) const
{return ptr_ - other.ptr_;}
array_iter operator-(difference_type n) const
{return array_iter(ptr_ - n);}
template <class OtherT> bool operator==(const array_iter<OtherT>& other)
const {return ptr_ == other.ptr_;}
template <class OtherT> bool operator!=(const array_iter<OtherT>& other)
const {return ptr_ != other.ptr_;}
template <class OtherT> bool operator<(const array_iter<OtherT>& other)
const {return ptr_ < other.ptr_;}
template <class OtherT> bool operator>(const array_iter<OtherT>& other)
const {return ptr_ > other.ptr_;}
template <class OtherT> bool operator<=(const array_iter<OtherT>& other)
const {return ptr_ <= other.ptr_;}
```