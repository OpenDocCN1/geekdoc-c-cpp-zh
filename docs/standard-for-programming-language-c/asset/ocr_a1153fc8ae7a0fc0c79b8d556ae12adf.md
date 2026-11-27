Throws: shall not throw exceptions when f is a function pointer or a reference_wrapper<T> for some T. Otherwise, may throw bad_alloc or any exception thrown by F's copy or move constructor.

`function& operator=(const function& f);`

Effects: As if by function(f).swap(*this);

Returns: *this.

`function& operator=(function&& f);`

Effects: Replaces the target of *this with the target of f.

Returns: *this.

`function& operator=(nullptr_t) noexcept;`

Effects: If *this != nullptr, destroys the target of this.

Postconditions: !(*this).

Returns: *this.

`template<class F> function& operator=(F&& f);`

Effects: As if by: function(std::forward<F>(f)).swap(*this);

Returns: *this.

Remarks: This assignment operator shall not participate in overload resolution unless decay_t<F> is Lvalue-Callable [20.14.13.2] for argument types ArgTypes... and return type R.

`template<class F> function& operator=(reference_wrapper<F> f) noexcept;`

Effects: As if by: function(f).swap(*this);

Returns: *this.

`~function();`

Effects: If *this != nullptr, destroys the target of this.

# 20.14.13.2.2 function modifiers [func.wrap.func.mod]

`void swap(function& other) noexcept;`

Effects: interchanges the targets of *this and other.

# 20.14.13.2.3 function capacity [func.wrap.func.cap]

`explicit operator bool() const noexcept;`

Returns: true if *this has a target, otherwise false.

# 20.14.13.2.4 function invocation [func.wrap.func.inv]

`R operator()(ArgTypes... args) const;`

Returns: INVOKE(f, std::forward<ArgTypes>(args)..., R) (20.14.3), where f is the target object (20.14.2) of *this.

Throws: bad_function_call if !*this; otherwise, any exception thrown by the wrapped callable object.

# 20.14.13.2.5 function target access [func.wrap.func.targ]

`const type_info& target_type() const noexcept;`