Instead, you have to code by using a cast:

```
va[std::slice(0,4,3)]
 = static_cast<valarray<double>>(va[std::slice(1,4,3)]) *
 static_cast<valarray<double>>(va[std::slice(2,4,3)]);
```

or by using an old-style cast:

```
va[std::slice(0,4,3)]
 = std::valarray<double>(va[std::slice(1,4,3)]) *
 std::valarray<double>(va[std::slice(2,4,3)]);
```

This is tedious and error prone. Even worse, without good optimization, it may cost performance because each cast creates a temporary object, which could be avoided without the cast.

To make the handling a bit more convenient, you can use the following function template:

```
// template to convert valarray subset into valarray
template <typename T>
inline
std::valarray<typename T::value_type> VA (const T& valarray_subset)
{
 return std::valarray<typename T::value_type>(valarray_subset);
}
```

By using this template, you could write

```
va[std::slice(0,4,3)] = VA(va[std::slice(1,4,3)]) *
 VA(va[std::slice(2,4,3)]); // OK
```

However, the performance penalty remains.

If you use a certain element type, you could also use a simple type definition:

```
typedef valarray<double> VAD;
```

By using this type definition, you could also write

```
va[std::slice(0,4,3)] = VAD(va[std::slice(1,4,3)]) *
 VAD(va[std::slice(2,4,3)]); // OK
```

provided that the elements of va have type double.

# Slices

A slice defines a set of indices that has three properties:

+   1. The starting index
+   2. The number of elements (size)
+   3. The distance between elements (stride)

You can pass these three properties exactly in the same order as parameters to the constructor of class slice. For example, the following expression specifies four elements, starting with index 2 with distance 3:

```
std::slice(2,4,3)
```