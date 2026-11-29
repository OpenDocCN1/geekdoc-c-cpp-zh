```
template<typename... VValues>

tuple& operator=(const tuple<VValues...>& other) // assignment
{
    m_head = other.head();
    tail() = other.tail();
    return *this;
}
// ...
protected:
    Head m_head;
private:
    Add_reference<const Head& head() { return m_head; }
    Add_const_reference<const Head& head() const { return m_head; }

inherited& tail() { return std::get<1>(m_tail); }
const inherited& tail() const { return std::get<1>(m_tail); }
```

There is no guarantee that std::tuple is implemented as hinted here. In fact, several popular implementations derive from a helper class (also a variadic class template), so as to get the element layout in memory to be the same as a struct with the same member types.

The “add reference” type functions add a reference to a type if it isn’t a reference already. They are used to avoid copying (§35.4.1).

Curiously, std::tuple does not provide head() and tail() functions, so I made them private. In fact, tuple does not provide any member functions for accessing an element. If you want to access an element of a tuple, you must (directly or indirectly) call a function that splits it into a value and ... If I want head() and tail() for the standard-library tuple, I can write them:

```
template<typename Head, typename... Tail>
Head head(tuple<Head, Tail...>& t)
{
    return std::get<0>(t); // get first element of t (§34.2.4.2)
}

template<typename Head, typename... Tail>
Tail... tail(tuple<Head, Tail...>& t)
{
    return /* details */;
}
```

The “details” of the definition of tail() are ugly and complicated. If the designers of tuple had meant for us to use tail() on a tuple, they would have provided it as a member. Given tuple, we can make tuples and copy and manipulate them:

```
tuple<string,vector<double>> tt{"hello",{1,2,3,4},1,2};
string h = head(tt.head); // “hello”
tuple<vector<int>,double> t2 = tail(tt,tail); // {{1,2,3,4},1,2};
```

It can get tedious to mention all of those types. Instead, we can deduce them from argument types.