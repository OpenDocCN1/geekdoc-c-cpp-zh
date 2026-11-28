# 9.5 Iterators and Iterators

![](bbox=[0.9, 0.04, 0.95, 0.08])

```
	namespace std {
		struct output_iterator_tag { };
		struct input_iterator_tag { };
		struct forward_iterator_tag
		: public input_iterator_tag { };
		struct bidirectional_iterator_tag
		: public forward_iterator_tag { };
		struct random_access_iterator_tag
		: public bidirectional_iterator_tag { };
	}

```

Note that inheritance is used. So, for example, any forward iterator is a kind of input iterator. However, note that the tag for forward iterators is derived only from the tag for input iterators, not from the tag for output iterators. Thus, any forward iterator is not a kind of output iterator. Only a mutable forward iterator also fulfills the requirements of output iterators (see Section 9.2, page 433), but no specific category exists for this.

If you write generic code, you might not be interested only in the iterator category. For example, you may need the type of the elements to which the iterator refers. Therefore, the C++ standard library provides a special template structure to define the iterator traits. This structure contains all relevant information about an iterator and is used as a common interface for all the type definitions an iterator should have (the category, the type of the elements, and so on).

```
	namespace std {
		template <typename T>
		struct iterator_traits {
			typedef typename T::iterator_category iterator_category;
			typedef typename T::value_type          value_type;
			typedef typename T::difference_type     difference_type;
			typedef typename T::pointer               pointer;
			typedef typename T::reference             reference;
		};
	}

```

In this template, T stands for the type of the iterator. Thus, you can write code that, for any iterator, uses its category, the type of its elements, and so on. For example, the following expression yields the value type of iterator type T:

```
	typename std::iterator_traits<T>::value_type
```

This structure has two advantages:

+   1. It ensures that an iterator provides all type definitions.
+   2. It can be (partially) specialized for (sets of) special iterators.

The latter is done for ordinary pointers that also can be used as iterators: