
```
function& operator=(const function&);
function& operator=(function&&);
function& operator=(nullptr_t);
template<class F> function& operator=(F&);
template<class F> function& operator=(reference_wrapper<F>) noexcept;

~function();

// 20.8.11.2.2, function modifiers:
void swap(function&) noexcept;
template<class F, class A> void assign(F&, const A&);

// 20.8.11.2.3, function capacity:
explicit operator bool() const noexcept;

// 20.8.11.2.4, function invocation:
R operator()(ArgTypes...) const;

// 20.8.11.2.5, function target access:
const std::type_info& target_type() const noexcept;
template <typename T> T* target() noexcept;
template <typename T> const T* target() const noexcept;

};

// 20.8.11.2.6, Null pointer comparisons:
template<class R, class... ArgTypes>
bool operator==(const function<R(ArgTypes...)>&, nullptr_t) noexcept;

template <class R, class... ArgTypes>
bool operator==(nullptr_t, const function<R(ArgTypes...)>&) noexcept;

template <class R, class... ArgTypes>
bool operator!=(const function<R(ArgTypes...)>&, nullptr_t) noexcept;

template <class R, class... ArgTypes>
bool operator!=(nullptr_t, const function<R(ArgTypes...)>&) noexcept;

// 20.8.11.2.7, specialized algorithms:
template <class R, class... ArgTypes>
void swap(function<R(ArgTypes...)>&, function<R(ArgTypes...)>&);

template<class R, class... ArgTypes, class Alloc>
struct uses_allocator<function<R(ArgTypes...)>, Alloc>
: true_type { };
}
```

1 The function class template provides polymorphic wrappers that generalize the notion of a function pointer. Wrappers can store, copy, and call arbitrary callable objects (20.8.1), given a call signature (20.8.1), allowing functions to be first-class objects.

2 A callable object f of type F is Callable for argument types ArgTypes and return type R if the expression INVOKE(f, declval<ArgTypes>()..., R), considered as an unevaluated operand (Clause 5), is well formed (20.8.2).

§ 20.8.11.2

The function class template is a call wrapper (20.8.1) whose call signature (20.8.1) is R(ArgTypes...).

## 20.8.11.2.1 function construct/copy/destroy [func.wrap.func.con]

When any function constructor that takes a first argument of type allocator_arg_t is invoked, the second argument shall have a type that conforms to the requirements for Allocator (Table 17.6.3.5). A copy of the allocator argument is used to allocate memory, if necessary, for the internal data structures of the constructed function object.

```
function() noexcept;
template <class A> function(allocator_arg_t, const A& a) noexcept;
```

Postconditions: !*this.

```
function(nullptr_t) noexcept;
template <class A> function(allocator_arg_t, const A& a, nullptr_t) noexcept;
```

Postconditions: !*this.

```
function(const function& f);
template <class A> function(allocator_arg_t, const A& a, const function& f);
```

Postconditions: !*this if !f; otherwise, *this targets a copy of f.target().

Throws: shall not throw exceptions if f's target is a callable object passed via reference_wrapper or a function pointer. Otherwise, may throw bad_alloc or any exception thrown by the copy constructor of the stored callable object. [Note: Implementations are encouraged to avoid the use of dynamically allocated memory for small callable objects, for example, where f's target is an object holding only a pointer or reference to an object and a member function pointer. — end note]

```
function(function&& f);
template <class A> function(allocator_arg_t, const A& a, function&& f);
```

Effects: If !f, *this has no target; otherwise, move-constructs the target of f into the target of *this, leaving f in a valid state with an unspecified value.

```
template<class F> function(F f);
template <class F, class A> function(allocator_arg_t, const A& a, F f);
```

Requires: F shall be CopyConstructible. f shall be Callable (20.8.11.2) for argument types ArgTypes and return type R. The copy constructor and destructor of A shall not throw exceptions.

Postconditions: *this if any of the following hold:

- f is a NULL function pointer.
- f is a NULL pointer to member.
- F is an instance of the function class template, and !f

Otherwise, *this targets a copy of f initialized with std::move(f). [Note: Implementations are encouraged to avoid the use of dynamically allocated memory for small callable objects, for example, where f's target is an object holding only a pointer or reference to an object and a member function pointer. — end note]

Throws: shall not throw exceptions when f is a function pointer or a reference_wrapper<T> for some T. Otherwise, may throw bad_alloc or any exception thrown by F's copy or move constructor.

```
function& operator=(const function& f);
```

Effects: function(f).swap(*this);
Returns: *this
function& operator=(function&& f);
Effects: Replaces the target of *this with the target of f.
Returns: *this
function& operator=(nullptr_t);
Effects: If *this != NULL, destroys the target of this.
Postconditions: !(*this).
Returns: *this
template<class F> function& operator=(F&& f);
Effects: function(std::forward<F>(f)).swap(*this);
Returns: *this
template<class F> function& operator=(reference_wrapper<F> f) noexcept;
Effects: function(f).swap(*this);
Returns: *this

## 20.8.11.2.2 function modifiers [func.wrap.func.mod]

```
void swap(function& other) noexcept;
```

Effects: interchanges the targets of *this and other.

```
template<class F, class A>
void assign(F& f, const A& a);
```

Effects: function(allocator_arg, a, std::forward<F>(f)).swap(*this)

## 20.8.11.2.3 function capacity [func.wrap.func.cap]

```
explicit operator bool() const noexcept;
```

Returns: true if *this has a target, otherwise false.

## 20.8.11.2.4 function invocation [func.wrap.func.inv]

```
R operator()(ArgTypes... args) const
```

Effects: INVOKE(f, std::forward<ArgTypes>(args)..., R) (20.8.2), where f is the target object (20.8.1) of *this.

Returns: Nothing if R is void, otherwise the return value of INVOKE(f, std::forward<ArgTypes>(args)..., R).

§ 20.8.11.2.4

3 Throws: bad_function_call if !*this; otherwise, any exception thrown by the wrapped callable object.

## 20.8.11.2.5 function target access [func.wrap.func.targ]

```
const std::type_info& target_type() const noexcept;
```

1 Returns: If *this has a target of type T, typeid(T); otherwise, typeid(void).

```
template<typename T> T* target() noexcept;
template<typename T> const T* target() const noexcept;
```

2 Requires: T shall be a type that is Callable (20.8.11.2) for parameter types ArgTypes and return type R.

3 Returns: If target_type() == typeid(T) a pointer to the stored function target; otherwise a null pointer.

## 20.8.11.2.6 null pointer comparison operators [func.wrap.func.nullptr]

```
template <class R, class... ArgTypes> bool operator==(const function<R(ArgTypes...)>& f, nullptr_t) noexcept;
template <class R, class... ArgTypes> bool operator==(nullptr_t, const function<R(ArgTypes...)>& f) noexcept;
```

1 Returns: !f.

```
template <class R, class... ArgTypes> bool operator!=(const function<R(ArgTypes...)>& f, nullptr_t) noexcept;
template <class R, class... ArgTypes> bool operator!=(nullptr_t, const function<R(ArgTypes...)>& f) noexcept;
```

2 Returns: (bool) f.

## 20.8.11.2.7 specialized algorithms [func.wrap.func.alg]

```
template<class R, class... ArgTypes> void swap(function<R(ArgTypes...)>& f1, function<R(ArgTypes...)>& f2);
```

1 Effects: f1.swap(f2);

## 20.8.12 Class template hash [unord.hash]

1 The unordered associative containers defined in 23.5 use specializations of the class template hash as the default hash function. For all object types Key for which there exists a specialization hash<Key>, the instantiation hash<Key> shall:

- satisfy the Hash requirements (17.6.3.4), with Key as the function call argument type, the DefaultConstructible requirements (Table 19), the CopyAssignable requirements (Table 23).
- be swappable (17.6.3.2) for lvalues,
- provide two nested types result_type and argument_type which shall be synonyms for size_t and Key, respectively,
- satisfy the requirement that if k1 == k2 is true, h(k1) == h(k2) is also true, where h is an object of type hash<Key> and k1 and k2 are objects of type Key;

§ 20.8.12
