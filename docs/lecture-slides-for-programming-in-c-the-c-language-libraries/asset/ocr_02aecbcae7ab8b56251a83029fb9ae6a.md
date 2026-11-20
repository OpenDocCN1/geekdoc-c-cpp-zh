# Random-Access Iterator Example: Iterator Class Without Boost (3)

```
template <class OtherT> bool operator>=(const array_iter<OtherT>& other)
const {return ptr_ >= other.ptr_;}
private:
template <class> friend class array_iter;
T* ptr_; // pointer to array element
};
template <class T>
array_iter<T> operator+(typename array_iter<T>::difference_type n,
const array_iter<T>& iter) {return array_iter<T>(iter) += n;}
```