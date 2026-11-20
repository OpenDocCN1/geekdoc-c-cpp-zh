+   code for moving from source src to destination dst:

```
std::swap(src.data_, dst.data_);
std::swap(src.size_, dst.size_);
```

+   moving only requires updating data_ and size_ data members

+   although not considered here, could also free data array associated with src if desirable to release memory as soon as possible

+   moving proceeds as follows:

![](bbox=[0.126, 0.463, 0.876, 0.903])