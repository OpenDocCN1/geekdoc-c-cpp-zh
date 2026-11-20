# Containers, Allocators, and the Default Allocator

+   container class templates typically take allocator type as parameter

+   this allows more than one memory allocation policy to be used with given container class template

+   in case of standard library, many container class templates take allocator type as template parameter, including:
+   - vector, list
+   - set, multiset, map, multimap
+   - unordered_set, unordered_multiset, unordered_map, unordered_multimap

+   all container class templates in standard library that take allocator as parameter use default of std::allocator<T> where T must be type of element held by container

+   std::allocator employs operator new and operator delete for memory allocation

+   in many contexts, default allocator is quite adequate