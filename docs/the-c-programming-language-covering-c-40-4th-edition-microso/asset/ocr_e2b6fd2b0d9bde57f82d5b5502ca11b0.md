+   - T<sub>1</sub> is int and T<sub>2</sub> is uint, or ulong.

+   - T<sub>1</sub> is long and T<sub>2</sub> is ulong.

# ### 7.5.3.6 Overloading in Generic Classes

While signatures as declared must be unique, it is possible that substitution of type arguments might result in identical signatures. In such cases, the tie-breaking rules of overload resolution above will pick the most specific member.

The following examples show overloads that are valid and invalid according to this rule:

```
interface I1<T> { ... }
interface I2<T> { ... }

class G1<U>
{
    int F1(U u);             // Overload resolution for G<int>.F1
    int F1(int j);           // will pick nongeneric
    void F2(I1<U> a);        // Valid overload
    void F2(I2<U> a);
}

class G2<U, V>
{
    void F3(U u, V v);       // Valid, but overload resolution for
    void F3(V v, U u);       // G2<int,int>.F3 will fail

    void F4(U u, I1<V> v);   // Valid, but overload resolution for
    void F4(I1<V> v, U u);   // G2<I1<int>,int>.F4 will fail

    void F5(U u, I1<V> v2);  // Valid overload
    void F5(V v1, U u2);

    void F6(ref U u);        // Valid overload
    void F6(out V v);
}
```

# ### 7.5.4 Compile-Time Checking of Dynamic Overload Resolution

For most dynamically bound operations, the set of possible candidates for resolution is unknown at compile time. In certain cases, however, the candidate set is known at compile time:

+   • Static method calls with dynamic arguments.

+   • Instance method calls where the receiver is not a dynamic expression.

+   • Indexer calls where the receiver is not a dynamic expression.

+   • Constructor calls with dynamic arguments.