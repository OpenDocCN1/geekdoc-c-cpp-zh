+   [10] iterator_traits are an implementation detail; prefer to use them implicitly; §33.1.3.

+   [11] Use base() to extract an iterator from a reverse_iterator; §33.2.1.

+   [12] You can use an insert iterator to add elements to a container; §33.2.2.

+   [13] A move_iterator can be used to make copy operations into move operations; §33.2.3.

+   [14] Make sure that your containers can be traversed using a range-for; §33.3.

+   [15] Use bind() to create variants of functions and function objects; §33.5.1.

+   [16] Note that bind() dereferences references early; use ref() if you want to delay dereferencing; §33.5.1.

# 972 STL Iterators

# Chapter 33

+   [17] A mem_fn() or a lambda can be used to convert the p->f(a) calling convention into f(p,a); §33.5.2.

+   [18] Use function when you need a variable that can hold a variety of callable objects; §33.5.3.