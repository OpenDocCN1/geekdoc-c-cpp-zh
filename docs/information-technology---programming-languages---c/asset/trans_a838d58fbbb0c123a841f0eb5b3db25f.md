

};
}
namespace std {
template <class Arg1, class Arg2, class Result>
struct binary_function {
  typedef Arg1 first_argument_type;
  typedef Arg2 second_argument_type;
  typedef Result result_type;
};
}

## D.8.2 函数适配器

适配器 ptr_fun、mem_fun、mem_fun_ref 及其对应的返回类型已弃用。[注：函数模板 bind (20.8.9.1) 提供了更好的解决方案。—— 结束注]

### D.8.2.1 指向函数的指针的适配器

为了允许指向（一元和二元）函数的指针与函数适配器协同工作，库提供了：

```
template <class Arg, class Result>
class pointer_to_unary_function : public unary_function<Arg, Result> {
public:
  explicit pointer_to_unary_function(Result (*f)(Arg));
  Result operator()(Arg x) const;
};
```

operator() 返回 f(x)。

```
template <class Arg, class Result>
pointer_to_unary_function<Arg, Result> ptr_fun(Result (*f)(Arg));
```

返回：pointer_to_unary_function<Arg, Result>(f)。

```
template <class Arg1, class Arg2, class Result>
class pointer_to_binary_function : public binary_function<Arg1, Arg2, Result> {
public:
  explicit pointer_to_binary_function(Result (*f)(Arg1, Arg2));
  Result operator()(Arg1 x, Arg2 y) const;
};
```

operator() 返回 f(x,y)。

```
template <class Arg1, class Arg2, class Result>
pointer_to_binary_function<Arg1, Arg2, Result> ptr_fun(Result (*f)(Arg1, Arg2));
```

返回：pointer_to_binary_function<Arg1, Arg2, Result>(f)。

[ 示例：

```
int compare(const char*, const char*);
replace_if(v.begin(), v.end(),
           not1(bind2nd(ptr_fun(compare), "abc")), "def");
```

将序列 v 中的每个 abc 替换为 def。—— 结束示例]

### D.8.2.2 指向成员的指针的适配器 [depr.member.pointer.adaptors]

1 以下内容的目的是为指向成员的指针提供与 D.8.2.1 中为指向函数的指针所提供的相同设施。

```
template <class S, class T> class mem_fun_t
     : public unary_function<T*, S> {
public:
    explicit mem_fun_t(S (T::*p)());
    S operator()(T* p) const;
};
```

2 mem_fun 使用给定的指针参数调用其初始化时指定的成员函数。

```
template <class S, class T, class A> class mem_fun1_t
     : public binary_function<T*, A, S> {
public:
    explicit mem_fun1_t(S (T::*p)(A));
    S operator()(T* p, A x) const;
};
```

3 mem_fun1_t 使用给定的指针参数和适当类型的附加参数调用其初始化时指定的成员函数。

```
template<class S, class T> mem_fun_t<S,T>
mem_fun(S (T::*f)());
template<class S, class T, class A> mem_fun1_t<S,T,A>
mem_fun(S (T::*f)(A));
```

4 mem_fun(&X::f) 返回一个对象，通过该对象可以在给定指向 X 的指针（后跟 f 所需的参数，如果有的话）的情况下调用 X::f。

```
template <class S, class T> class mem_fun_ref_t
     : public unary_function<T, S> {
public:
    explicit mem_fun_ref_t(S (T::*p)());
    S operator()(T& p) const;
};
```

5 mem_fun_ref_t 使用给定的引用参数调用其初始化时指定的成员函数。

```
template <class S, class T, class A> class mem_fun1_ref_t
     : public binary_function<T, A, S> {
public:
    explicit mem_fun1_ref_t(S (T::*p)(A));
    S operator()(T& p, A x) const;
};
```

6 mem_fun1_ref_t 使用给定的引用参数和适当类型的附加参数调用其初始化时指定的成员函数。

```
template<class S, class T> mem_fun_t<S,T>
mem_fun_ref(S (T::*f)());
template<class S, class T, class A> mem_fun_ref_t<S,T,A>
mem_fun_ref(S (T::*f)(A));
```

7 mem_fun_ref(&X::f) 返回一个对象，通过该对象可以在给定指向 X 的引用（后跟 f 所需的参数，如果有的话）的情况下调用 X::f。

```
template <class S, class T> class const_mem_fun_t
    : public unary_function<const T*, S> {
  public:
    explicit const_mem_fun_t(S (T::*p)() const);
    S operator()(const T* p) const;
  };
```

const_mem_fun_t 使用给定的指针参数调用其初始化时指定的成员函数。

```
template <class S, class T, class A> class const_mem_fun1_t
    : public binary_function<const T*, A, S> {
  public:
    explicit const_mem_fun1_t(S (T::*p)(A) const);
    S operator()(const T* p, A x) const;
  };
```

const_mem_fun1_t 使用给定的指针参数和适当类型的附加参数调用其初始化时指定的成员函数。

```
template<class S, class T> const_mem_fun_t<S,T>
    mem_fn(S (T::*f)() const);
template<class S, class T, class A> const_mem_fun1_t<S,T,A>
    mem_fn(S (T::*f)(A) const);
```

mem_fn(&X::f) 返回一个对象，通过该对象可以在给定指向 X 的指针（后跟 f 所需的参数，如果有的话）的情况下调用 X::f。

```
template <class S, class T> class const_mem_fun_ref_t
    : public unary_function<T, S> {
  public:
    explicit const_mem_fun_ref_t(S (T::*p)() const);
    S operator()(const T& p) const;
  };
```

const_mem_fun_ref_t 使用给定的引用参数调用其初始化时指定的成员函数。

```
template <class S, class T, class A> class const_mem_fun1_ref_t
    : public binary_function<T, A, S> {
  public:
    explicit const_mem_fun1_ref_t(S (T::*p)(A) const);
    S operator()(const T& p, A x) const;
  };
```

const_mem_fun1_ref_t 使用给定的引用参数和适当类型的附加参数调用其初始化时指定的成员函数。

```
template<class S, class T> const_mem_fun_ref_t<S,T>
    mem_fn_ref(S (T::*f)() const);
template<class S, class T, class A> const_mem_fun1_ref_t<S,T,A>
    mem_fn_ref(S (T::*f)(A) const);
```

mem_fn_ref(&X::f) 返回一个对象，通过该对象可以在给定指向 X 的引用（后跟 f 所需的参数，如果有的话）的情况下调用 X::f。

## D.9 绑定器

绑定器 binder1st、bind1st、binder2nd 和 bind2nd 已弃用。[ 注：函数模板 bind (20.8.9) 提供了更好的解决方案。—— 结束注]

### D.9.1 类模板 binder1st [depr.lib.binder.1st]

```
template <class Fn>
class binder1st
: public unary_function<typename Fn::second_argument_type,
typename Fn::result_type> {
protected:
  Fn op;
  typename Fn::first_argument_type value;
public:
  binder1st(const Fn& x,
            const typename Fn::first_argument_type& y):
    op(x), value(y) {}
  typename Fn::result_type
  operator()(const typename Fn::second_argument_type& x) const;
  typename Fn::result_type
  operator()(typename Fn::second_argument_type& x) const;
};
```

- 1 构造函数用 x 初始化 op，用 y 初始化 value。
- 2 operator() 返回 op(value, x)。

### D.9.2 bind1st [depr.lib.bind.1st]

```
template <class Fn, class T> binder1st<Fn> bind1st(const Fn& fn, const T& x);
```

- 1 返回：binder1st<Fn>(fn, typename Fn::first_argument_type(x))。

### D.9.3 类模板 binder2nd [depr.lib.binder.2nd]

```
template <class Fn>
class binder2nd
: public unary_function<typename Fn::first_argument_type,
typename Fn::result_type> {
protected:
  Fn op;
  typename Fn::second_argument_type value;
public:
  binder2nd(const Fn& x,
            const typename Fn::second_argument_type& y):
    op(x), value(y) {}
  typename Fn::result_type
  operator()(const typename Fn::first_argument_type& x) const;
  typename Fn::result_type
  operator()(typename Fn::first_argument_type& x) const;
};
```

- 1 构造函数用 x 初始化 op，用 y 初始化 value。
- 2 operator() 返回 op(x,value)。

### D.9.4 bind2nd [depr.lib.bind.2nd]

```
template <class Fn, class T>
binder2nd<Fn> bind2nd(const Fn& op, const T& x);
```

- 1 返回：binder2nd<Fn>(op, typename Fn::second_argument_type(x))。
- 2 [示例：
   find_if(v.begin(), v.end(), bind2nd(greater<int>(), 5));
   查找向量 v 中大于 5 的第一个整数；
   find_if(v.begin(), v.end(), bind1st(greater<int>(), 5));
   查找 v 中小于 5 的第一个整数。—— 结束示例]

## D.10 auto_ptr [depr.auto.ptr]

类模板 `auto_ptr` 已弃用。[ 注：类模板 `unique_ptr` (20.7.1) 提供了更好的解决方案。—— 结束注]

### D.10.1 类模板 auto_ptr [auto.ptr]

1 类模板 `auto_ptr` 存储通过 `new` 获得的对象的指针，并在其自身销毁时（例如离开块作用域 6.7 时）删除该对象。

2 类模板 `auto_ptr_ref` 仅用于说明目的。实现可以提供等效功能而无需提供此名称的模板。该模板持有对 `auto_ptr` 的引用。它被 `auto_ptr` 的转换使用，以允许 `auto_ptr` 对象传递给函数并从函数返回。

```
namespace std {
template <class Y> struct auto_ptr_ref; // exposition only

template <class X> class auto_ptr {
public:
    typedef X element_type;

    // D.10.1.1 construct/copy/destroy:
    explicit auto_ptr(X* p = 0) throw();
    auto_ptr(auto_ptr&) throw();
    template<class Y> auto_ptr(auto_ptr<Y>&) throw();
    auto_ptr& operator=(auto_ptr&) throw();
    template<class Y> auto_ptr& operator=(auto_ptr<Y>&) throw();
    ~auto_ptr() throw();

    // D.10.1.2 members:
    X& operator*() const throw();
    X* operator->() const throw();
    X* get() const throw();
    X* release() throw();
    void reset(X* p = 0) throw();

    // D.10.1.3 conversions:
    auto_ptr(auto_ptr_ref<X>) throw();
    template <class Y> operator auto_ptr_ref<Y>() throw();
    template<class Y> operator auto_ptr<Y>() throw();
}
}
```

