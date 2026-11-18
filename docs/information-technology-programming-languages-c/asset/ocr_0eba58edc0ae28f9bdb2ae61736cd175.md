type for function objects that take one argument and `first_argument_type`, `second_argument_type`, and `result_type` for function objects that take two arguments.

+   2 The following member names are defined in addition to names specified in Clause 23.14:

```
namespace std {
template<class T> struct owner_less<shared_ptr<T>> {
  using result_type = bool;
  using first_argument_type = shared_ptr<T>;
  using second_argument_type = shared_ptr<T>;
};

template<class T> struct owner_less<weak_ptr<T>> {
  using result_type = bool;
  using first_argument_type = weak_ptr<T>;
  using second_argument_type = weak_ptr<T>;
};

template <class T> class reference_wrapper {
public:
  using result_type = see below; // not always defined
  using argument_type = see below; // not always defined
  using first_argument_type = see below; // not always defined
  using second_argument_type = see below; // not always defined
};

template <class T> struct plus {
  using first_argument_type = T;
  using second_argument_type = T;
  using result_type = T;
};

template <class T> struct minus {
  using first_argument_type = T;
  using second_argument_type = T;
  using result_type = T;
};

template <class T> struct multiplies {
  using first_argument_type = T;
  using second_argument_type = T;
  using result_type = T;
};

template <class T> struct divides {
  using first_argument_type = T;
  using second_argument_type = T;
  using result_type = T;
};

template <class T> struct modulus {
  using first_argument_type = T;
  using second_argument_type = T;
  using result_type = T;
};
};
```