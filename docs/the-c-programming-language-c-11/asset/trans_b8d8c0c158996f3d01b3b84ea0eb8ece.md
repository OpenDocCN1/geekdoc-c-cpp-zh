

call(g1<cnt>);
call(g1<const char*>("hello"));
call(g1<double>,1,2);
call(g1d,1,2);
call(g1d,"No way"); // error: wrong argument type for g1d()
call(g1d,1,2,"I can't count"); // error: too many arguments for g1d()
call(g2<double,string>,"1","world");

int i = 99; // testing with lvalues
const char* p = "Trying";
call(g2<double,string>,i,p);

call([]{ cout << "11\n"; });
call([](int i){ cout << 100 << i << "\n"; }, 17);
call([](){ cout << 11 << "\n"; });
}

I have to be specific about which specialization of a template function to pass because call() cannot deduce which one to use from the types of the other arguments.

## 28.6.4 标准库 tuple

The simple Tuple in §28.5 has an obvious weakness: it can handle at most four elements. This section presents the definition of the standard-library tuple (from <tuple>, §34.2.4.2) and explains the techniques used to implement it. The key difference between std::tuple and our simple Tuple is that the former uses variadic templates to remove the limitation on the number of elements. Here are the key definitions:

```
template<typename Head, typename... Tail>
class tuple<Head, Tail...> : private tuple<Tail...> // here is the recursion
{
/*
Basically, a tuple stores its head (first type,value) pairs
and derives from the tuple of its tail (the rest of the type(value) pairs).
Note that the type is encoded in the type, not stored as data
*/
typedef tuple<Tail...> inherited;
public:
constexpr tuple() {} // default: the empty tuple
// Construct tuple from separate arguments:
tuple(Add_const_reference<Head>& v, Add_const_reference<Tail>... vtail)
: m_head(v), inherited(vtail...) {}
// Construct tuple from another tuple:
template<typename... Vvalues>
tuple(const tuple<Vvalues...>& other)
: m_head(other.head()), inherited(other.tail()) {}
template<typename... VValues>
tuple& operator=(const tuple<VValues...>& other) // assignment
{
    m_head = other.head();
    tail() = other.tail();
    return *this;
}
...
protected:
    Head m_head;
private:
    Add_reference<Head> head() { return m_head; }
    Add_const_reference<Head> head() const { return m_head; }

    inherited& tail() { return *this; }
    const inherited& tail() const { return *this; }
};
```

There is no guarantee that std::tuple is implemented as hinted here. In fact, several popular implementations derive from a helper class (also a variadic class template), so as to get the element layout in memory to be the same as a struct with the same member types.

The “add reference” type functions add a reference to a type if it isn’t a reference already. They are used to avoid copying (§35.4.1).

Curiously, std::tuple does not provide head() and tail() functions, so I made them private. In fact, tuple does not provide any member functions for accessing an element. If you want to access an element of a tuple, you must (directly or indirectly) call a function that splits it into a value and .... If I want head() and tail() for the standard-library tuple, I can write them:

```
template<typename Head, typename... Tail>
Head head(tuple<Head,Tail...>& t)
{
    return std::get<0>(t); // get first element of t (§34.2.4.2)
}
```

```
template<typename Head, typename... Tail>
tuple<Tail&...> tail(tuple<Head,Tail...>& t)
{
    return /* details */;
}
```

The “details” of the definition of tail() are ugly and complicated. If the designers of tuple had meant for us to use tail() on a tuple, they would have provided it as a member.

Given tuple, we can make tuples and copy and manipulate them:

```
tuple<string,vector<double>> t1("hello",{1,2,3,4,12});
string h = head(t1); // "hello"
tuple<vector<int>,double> t2 = tail(t1); // {{1,2,3,4},{1,2}};
```

It can get tedious to mention all of those types. Instead, we can deduce them from argument types, for example, using the standard-library make_tuple():

```
template<typename... Types>
tuple<Types...> make_tuple(Types&&... args) // simplified (§iso.20.4.2.4)
{
    return tuple<Types...>(std::forward<Types>(args)...);
}
```

```
string s = "Hello";
vector<int> v = {1,2,3,4,5};
auto x = make_tuple(s,v,1.2);
```

The standard-library tuple has many more members than listed in the implementation above (hence the ...). In addition, the standard provides several helper functions. For example, get() is provided for element access (like get() from §28.5.2), so we can write:

```
auto t = make_tuple("Hello t", 4.3, 315);
double d = get<2>(t); // d becomes 315
```

So std::get() provides compile-time zero-based subscripting of std::tuples.

Every member of std::tuple is useful to someone and most are useful to many, but none adds to our understanding of variadic templates, so I do not go into details. There are constructors and assignments from the same type (copy and move), from other tuple types (copy and move), and from pairs (copy and move). The operations taking a std::pair argument use sized... (§28.6.2) to ensure that their target tuples have exactly two elements. There are (nine) constructors and assignments taking allocators (§34.4) and a swap() (§35.5.2).

Unfortunately, the standard library does not offer << or >> for tuple. Worse, writing a << for std::tuple is amazingly complicated because there is no simple and general way of iterating through the elements of a standard-library tuple. First we need a helper; it is a struct with two print() functions. One print() recurses through a list template elements, and the other stops the recursion when there is no more elements to print:

```
template<size_t N> // print element N and following elements
struct print_tuple {
    template<typename... T>
    typename enable_if<(N<sizeof...(T))>::type
    print(ostream& os, const tuple<T...>& t) const // nonempty tuple
    {
        os << ", " << get<N>(t); // print an element
        print_tuple<N+1>::print(os,t); // print the rest of the elements
    }

    template<typename... T>
    typename enable_if<(N>=sizeof...(T))>::type // empty tuple
    print(ostream&, const tuple<T...>&) const
    {
    }
};
```

The pattern is that of a recursive function with a terminating overload (like print() from §28.6.1).

However, note how it wastefully lets get<N>() count from 0 to N.

We can now write a << for tuple:

```
std::ostream& operator << (ostream& os, const tuple<>&) // the empty tuple
{
    return os << "{}";
}
```

```
template<typename T0, typename... T>
ostream& operator<<(ostream& os, const tuple<T0, T...>& t) // a nonempty tuple
{
    os << '{' << std::get<0>(t); // print first element
    print_tuple<1>::print(os,t); // print the rest of the elements
    return os << '}';
}
```

We can now print a tuple:

```
void user()
{
    cout << make_tuple() << "\n";
    cout << make_tuple("One meatball") << "\n";
    cout << make_tuple(1,2,"Tail!") << "\n";
}
```

## 28.7 SI 单位示例

Using constexpr and templates, we can compute just about anything at compile time. Providing input for such computations can be tricky, but we can always #include data into the program text. However, I prefer simpler examples that in my opinion stand a better chance when it comes to maintenance. Here, I will show an example that provides a reasonable tradeoff between implementation complexity and utility. The compilation overhead is minimal and there is no run-time overhead. The example is to provide a small library for computations using units, such as meters, kilograms, and seconds. These MKS units are a subset of the international standard (SI) units used universally in science. The example is chosen to show how the simplest metaprogramming techniques can be used in combination with other language features and techniques.

We want to attach units to our values, so as to avoid meaningless computations. For example:

```
auto distance = 10.m; // 10 meters
auto time = 20.s; // 20 seconds
auto speed = distance/time; // 5 m/s (meters per second)
if (speed == 20) // error: 20 is dimensionless
// ...
if (speed == distance) // error: can't compare m to m/s
// ...
```

