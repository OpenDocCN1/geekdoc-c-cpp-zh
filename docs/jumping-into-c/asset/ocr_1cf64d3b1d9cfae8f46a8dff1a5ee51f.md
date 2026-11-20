messages are difficult to read because they expand out template parameters to their full types—even template parameters that you don't normally use (because they are provided as default parameters).

For example, take this innocent looking declaration of a vector:

```
vector<int, int> vec;
```

There's one tiny problem with this declaration—it should have only one template parameter. But when you compile it, you get a crazy number of errors:

```
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h: In instantiation
of 'std::Vector_Base<int, int>':
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h:159:
instantiated from 'std::vector<int, int>'
template_err.cc:6:   instantiated from here
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h:78: error: 'int'
is not a class, struct, or union type
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h:95: error: 'int'
is not a class, struct, or union type
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h:99: error: 'int'
is not a class, struct, or union type
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h: In instantiation
of 'std::Vector_Base<int, int>::Vector_impl':
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h:123:
instantiated from 'std::vector_base<int, int>'
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h:159:
instantiated from 'std::vector<int, int>'
template_err.cc:6:   instantiated from here
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h:82: error: 'int'
is not a class, struct, or union type
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h:86: error: 'int'
is not a class, struct, or union type
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h: In instantiation
of 'std::vector<int, int>':
template_err.cc:6:   instantiated from here
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h:161: error: 'int'
is not a class, struct, or union type
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h:193: error: no
members matching 'std::Vector_base<int, int>::M_get_Tp_allocator' in
'struct std::Vector_base<int, int>'
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h: In destructor
```