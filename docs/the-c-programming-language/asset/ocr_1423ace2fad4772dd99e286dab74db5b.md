```
```text
        template<>
        bool less(const char* a, const char* b)
        {    return strcmp(a,b)<0;
        }
```
```

I prefer this shorter form of declaration. We can go further still. With this last version the distinction between specialization and overloading has become razor thin and largely irrelevant, so we can simply write:

```
```text
        bool less(const char* a, const char* b)
        {    return strcmp(a,b)<0;
        }
```
```

Now that we have “specialized” less() to a version that is semantically correct, we can consider what we might do for swap(). The standard-library swap() is correct for our use and has already been optimized for every type that has efficient move operations. Therefore, when we used swap() instead of the three potentially expensive copy operations, we improved performance for a large number of argument types.

Specialization comes in handy when an irregularity of an argument type causes the general algorithm to give an undesired result (such as less() for C-style strings). These “irregular types” are often the built-in pointer and array types.

# 25.3.4.2  Specialization That Is Not Overloading

How does a specialization differ from overloading? From a technical point of view, they differ because individual functions take part in overloading whereas only the primary template takes part in specialization (§25.3.1.1). However, I can’t think of an example where that makes a practical difference.

There are a few uses of function specializations. For example, we can select among functions taking no arguments:

```
```text
        template<typename T> T max_value();    // no definition

        template<> constexpr int max_value<int>() { return INT_MAX; }
        template<> constexpr char max_value<char>() { return CHAR_MAX; }
        // ...
```
```

```
```text
        template<typename Iter>
        Iter my_algo(Iter p)
        {
                auto x = max_value<Value_type<Iter>()>;      // works for types with specialized max_value()
                // ...
        }
```
```

I used the type function Value_type<> to get the type of the object pointed to by an Iter (§24.4.2). To get a roughly equivalent effect with overloading, we would have to pass a dummy (unused) argument. For example: