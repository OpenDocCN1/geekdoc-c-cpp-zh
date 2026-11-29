```
class Nil {};

template<int I, typename T1 = Nil, typename T2 = Nil, typename T3 = Nil, typename T4 = Nil>
struct select;

template<int I, typename T1 = Nil, typename T2 = Nil, typename T3 = Nil, typename T4 = Nil>
using Select = typename select<I,T1,T2,T3,T4>::type;
```

*// Specializations for 0-3:*

template<typename T1, typename T2, typename T3, typename T4>
struct select<0,T1,T2,T3,T4> { using type = T1; };  *// specialize for N==0*

template<typename T1, typename T2, typename T3, typename T4>
struct select<1,T1,T2,T3,T4> { using type = T2; };  *// specialize for N==1*

template<typename T1, typename T2, typename T3, typename T4>
struct select<2,T1,T2,T3,T4> { using type = T3; };  *// specialize for N==2*

template<typename T1, typename T2, typename T3, typename T4>
struct select<3,T1,T2,T3,T4> { using type = T4; };  *// specialize for N==3*

The general version of **select** should never be used, so I didn’t define it. I chose zero-based numbering to match the rest of C++. This technique is perfectly general: such specializations can present any aspect of the template arguments. We don’t really want to pick a maximum number of alternatives (here, four), but that problem can be addressed using variadic templates (§28.6). The result of picking a nonexistent alternative is to use the primary (general) template. For example:

`Select<5,int,double,char> x;`

In this case, that would lead to an immediate compile-time error as the general **Select** isn’t defined.

A realistic use would be to select the type for a function returning the Nth element of a tuple:

template<int N, typename T1, typename T2, typename T3, typename T4>
Select<N,T1,T2,T3,T4> get<Tuple<T1,T2,T3,T4>& t>;  *// see §28.5.2*

`auto x = get<2>(t);  *// assume that t is a Tuple*`

Here, the type of **x** will be whatever **T3** is for the **Tuple** called **t**. Indexing into tuples is zero-based.

Using variadic templates (§28.6), we can provide a far simpler and more general **select**:

template<unsigned N, typename... Cases>  *// general case; never instantiated*
struct select;

template<unsigned N, typename T, typename... Cases>
struct select<N,T,Cases...> { select<N-1,Cases...>* };