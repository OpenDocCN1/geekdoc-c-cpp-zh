
Returns: A reference to the iterator.

raw_storage_iterator& operator++();
Effects: Pre-increment: advances the iterator and returns a reference to the updated iterator.

raw_storage_iterator& operator++(int);
Effects: Post-increment: advances the iterator and returns the old value of the iterator.

OutputIterator base() const;
Returns: An iterator of type OutputIterator that points to the same value as *this points to.

## D.10 Temporary buffers [depr.temporary.buffer]

1 The header <memory> has the following additions:

```
namespace std {
template <class T>
pair<T*, ptrdiff_t> get_temporary_buffer(ptrdiff_t n) noexcept;
template <class T>
void return_temporary_buffer(T* p);
}
```

```
template <class T>
pair<T*, ptrdiff_t> get_temporary_buffer(ptrdiff_t n) noexcept;
```

2 Effects: Obtains a pointer to uninitialized, contiguous storage for N adjacent objects of type T, for some non-negative number N. It is implementation-defined whether over-aligned types are supported (3.11).

3 Remarks: Calling get_temporary_buffer with a positive number n is a non-binding request to return storage for n objects of type T. In this case, an implementation is permitted to return instead storage for a non-negative number N of such objects, where N != n (including N == 0). [Note: The request is non-binding to allow latitude for implementation-specific optimizations of its memory management. — end note]

4 Returns: If n < 0 or if no storage could be obtained, returns a pair P such that P.first is a null pointer value and P.second == 0; otherwise returns a pair P such that P.first refers to the address of the uninitialized storage and P.second refers to its capacity N (in the units of sizeof(T)).

```
template <class T> void return_temporary_buffer(T* p);
```

5 Effects: Deallocates the storage referenced by p.

6 Requires: p shall be a pointer value returned by an earlier call to get_temporary_buffer that has not been invalidated by an intervening call to return_temporary_buffer(T*).

7 Throws: Nothing.

## D.11 Deprecated type traits [depr.meta.types]

1 The header <type_traits> has the following addition:

```
namespace std {
template <class T> struct is_literal_type;
template <class T> constexpr bool is_literal_type_v = is_literal_type<T>::value;
}
```

2 Requires: remove_all_extents_t<T> shall be a complete type or cv void.

3 Effects: is_literal_type has a base-characteristic of true_type if T is a literal type (3.9), and a base-characteristic of false_type otherwise.

## D.12 Deprecated iterator primitives

### D.12.1 Basic iterator

1 The header <iterator> has the following addition:

```
namespace std {
    template<class Category, class T, class Distance = ptrdiff_t,
             class Pointer = T*, class Reference = T&>
    struct iterator {
        using iterator_category = Category;
        using value_type        = T;
        using difference_type   = Distance;
        using pointer           = Pointer;
        using reference         = Reference;
    };
}
```

2 The iterator template may be used as a base class to ease the definition of required types for new iterators.

3 [Note: If the new iterator type is a class template, then these aliases will not be visible from within the iterator class's template definition, but only to callers of that class. — end note]

4 [Example: If a C++ program wants to define a bidirectional iterator for some data structure containing double and such that it works on a large memory model of the implementation, it can do so with:

```
class MyIterator :
    public iterator<bidirectional_iterator_tag, double, long, T*, T&> {
    // code implementing ++, etc.
};
```
]

## D.13 Deprecated shared_ptr observers

1 The following member is defined in addition to those members specified in 20.11.2.2:

```
namespace std {
    template<class T> class shared_ptr {
    public:
        bool unique() const noexcept;
    };
}
```

2 Returns: use_count() == 1.

## Cross references

This annex lists each section label and the corresponding section number and page number, in alphabetical order by label.

- accumulate (26.8.2) 1117
- adjacent_difference (26.8.11) 1123
- adjustfield.manip (27.5.6.2) 1163
- alg.adjacent_find (25.5.8) 1003
- alg.all_of (25.5.1) 1000
- alg.any_of (25.5.2) 1000
- alg.binary_search (25.7.3) 1022
- alg.copy (25.7.9) 1035
- alg.copy (25.6.1) 1008
- alg.count (25.5.9) 1004
- alg.equal (25.5.11) 1005
- alg.fill (25.6.6) 1012
- alg.fill (25.5.5) 1002
- alg.find_end (25.6.7) 1003
- alg.find_first_of (25.5.7) 1003
- alg.foreach (25.5.4) 1001
- alg.generate (25.6.7) 1013
- alg.heap_operations (25.7.7) 1030
- alg.is_permutation (25.5.12) 1006
- alg.lex.comparison (25.7.10) 1035
- alg.merge (25.7.5) 1025
- alg.min.max (25.7.8) 1032
- alg.modifying_operations (25.6) 1008
- alg.move (25.6.2) 1009
- alg.none_of (25.5.3) 1000
- alg.nonmodifying (25.5) 1000
- alg.nth_element (25.7.2) 1021
- alg.partitions (25.7.4) 1024
- alg.permutation_generators (25.7.11) 1036
- alg.random_sample (25.6.12) 1017
- alg.remove_shuffle (25.6.13) 1017
- alg.remove (25.6.8) 1013
- alg.replace (25.6.5) 1011
- alg.reverse (25.6.10) 1016
- alg.rotate (25.6.11) 1016
- alg.search (25.5.13) 1007
- alg.set_operations (25.7.6) 1027
- alg.sort (25.7.1) 1019
- alg.sorting (25.7) 1018
- alg.swap (25.6.3) 1010
- alg.transform (25.6.4) 1011

- alg.unique (25.6.9) 1014
- algorithm.stable (17.5.5.7) 470
- algorithm.syn (25.2) 978
- algorithms (25) 978
- algorithms.general (25.1) 978
- algorithms.parallel (25.4) 997
- algorithms.parallel.defns (25.4.1) 997
- algorithms.parallel.exceptions (25.4.4) 1000
- algorithms.parallel.exec (25.4.3) 998
- algorithms.parallel.overloads (25.4.5) 1000
- algorithms.parallel.user (25.4.2) 998
- algorithms.requirements (25.3) 996
- alloc.errors (18.6.3) 493
- allocator.adaptor (20.13) 638
- allocator.adaptor.cnstr (20.13.3) 640
- allocator.adaptor.members (20.13.4) 641
- allocator.adaptor.syn (20.13.1) 638
- allocator.adaptor.types (20.13.2) 640
- allocator.globals (20.10.9.2) 597
- allocator.members (20.10.9.1) 597
- allocator.requirements (17.5.3.5) 459
- allocator.requirements.completeness (17.5.3.5.1) 465
- allocator.tag (20.10.6) 593
- allocator.traits (20.10.8) 594
- allocator.traits.members (20.10.8.2) 596
- allocator.traits.types (20.10.8.1) 595
- allocator.uses (20.10.7) 594
- allocator.uses.construction (20.10.7.2) 594
- allocator.uses.trait (20.10.7.1) 594
- alt.headers (17.5.4.4) 467
- any (20.8) 574
- any.assign (20.8.3.2) 576
- any.bad_any_cast (20.8.2) 574
- any.class (20.8.3) 575
- any.cons (20.8.3.1) 575
- any.modifiers (20.8.3.3) 577
- any.nonmembers (20.8.4) 578
- any.observers (20.8.3.4) 578
- any.synop (20.8.1) 574
- arithmetic.operations (20.14.6) 650
- arithmetic.operations.divides (20.14.6.4) 651
- arithmetic.operations.minus (20.14.6.2) 650

- arithmetic.operations.modulus (20.14.6.5) 651
- arithmetic.operations.multiplies (20.14.6.3) 650
- arithmetic.operations.negate (20.14.6.6) 651
- arithmetic.operations.plus (20.14.6.1) 650
- array (23.3.7) 866
- array.cons (23.3.7.2) 867
- array.data (23.3.7.5) 868
- array.fill (23.3.7.6) 868
- array.overview (23.3.7.1) 866
- array.size (23.3.7.4) 868
- array.special (23.3.7.3) 867
- array.swap (23.3.7.7) 868
- array.syn (23.3.2) 863
- array.tuple (23.3.7.9) 868
- array.zero (23.3.7.8) 868
- assertions (19.3) 510
- assertions.assert (19.3.2) 510
- associative (23.4) 894
- associative.general (23.4.1) 894
- associative.map.syn (23.4.2) 894
- associative.reqmts (23.2.6) 840
- associative.reqmts.except (23.2.6.1) 850
- associative.set.syn (23.4.3) 896
- atomics (29) 1321
- atomics.fences (29.8) 1337
- atomics.flag (29.7) 1336
- atomics.general (29.1) 1321
- atomics.lockfree (29.4) 1326
- atomics.order (29.3) 1324
- atomics.syn (29.2) 1321
- atomics.types.generic (29.5) 1326
- atomics.types.operations (29.6) 1330
- atomics.types.operations.arith (29.6.3) 1330
- atomics.types.operations.general (29.6.1) 1330
- atomics.types.operations.pointer (29.6.4) 1330
- atomics.types.operations.req (29.6.5) 1330
- atomics.types.operations.temp1 (29.6.2) 1330
- back.insert.iter.cons (24.5.2.2.1) 962
- back.insert.iter.op* (24.5.2.2.3) 962
- back.insert.iter.op++ (24.5.2.2.4) 962
- back.insert.iter.op= (24.5.2.2.2) 962
- back.insert.iter.ops (24.5.2.2) 962
- back.insert.iterator (24.5.2.1) 961
- back.inserter (24.5.2.2.5) 962
- back.alloc (18.6.3.1) 493
- bad.cast (18.7.3) 497
- bad.exception (18.8.3) 499
- bad.typeid (18.7.4) 497
- basefield.manip (27.5.6.3) 1163
- basic (3) 36
- basic.align (3.11) 81
- basic.compound (3.9.2) 77
- basic.def (3.1) 36
- basic.def.odr (3.2) 38
- basic.fundamental (3.9.1) 76
- basic.funscope (3.3.5) 44
- basic.ios.cons (27.5.5.2) 1158
- basic.ios.members (27.5.5.3) 1159
- basic.life (3.8) 71
- basic.link (3.5) 60
- basic.lookup (3.4) 47
- basic.lookup.argdep (3.4.2) 51
- basic.lookup.classref (3.4.5) 59
- basic.lookup.elab (3.4.4) 58
- basic.lookup.qual (3.4.3) 53
- basic.lookup.udir (3.4.6) 60
- basic.lookup.unqual (3.4.1) 47
- basic.lval (3.10) 80
- basic.namescope (7.3) 173
- basic.scope (3.3) 41
- basic.scope.block (3.3.3) 43
- basic.scope.class (3.3.7) 45
- basic.scope.declarative (3.3.1) 41
- basic.scope.enum (3.3.8) 46
- basic.scope.hiding (3.3.10) 47
- basic.scope.namespace (3.3.6) 44
- basic.scope.pdecl (3.3.2) 42
- basic.scope.proto (3.3.4) 44
- basic.scope.temp (3.3.9) 46
- basic.start (3.6) 63
- basic.start.dynamic (3.6.3) 64
- basic.start.main (3.6.1) 63
- basic.start.static (3.6.2) 64
- basic.start.term (3.6.4) 66
- basic.stc (3.7) 67
- basic.stc.auto (3.7.3) 67
- basic.stc.dynamic (3.7.4) 68
- basic.stc.dynamic.allocation (3.7.4.1) 68
- basic.stc.dynamic.deallocation (3.7.4.2) 69
- basic.stc.dynamic.safety (3.7.4.3) 70
- basic.stc.inherit (3.7.5) 70
- basic.stc.static (3.7.1) 67
- basic.stc.thread (3.7.2) 67
- basic.string (21.3.2) 727
- basic.string.hash (21.3.5) 757
- basic.string.literals (21.3.6) 757
- basic.type.qualifier (3.9.3) 79
- basic.types (3.9) 74
- bidirectional.iterators (24.2.6) 949
- binary.search (25.7.1) 1023
- bitmask.types (17.4.2.1.4) 450
