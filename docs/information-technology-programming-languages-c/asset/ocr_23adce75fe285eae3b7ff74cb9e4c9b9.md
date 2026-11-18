+   1 Effects: Equivalent to shared_ptr(r).swap(*this).
+   2 Returns: *this.
+   3 [Note: The use count updates caused by the temporary object construction and destruction are not observable side effects, so the implementation may meet the effects (and the implied guarantees) via different means, without creating a temporary. In particular, in the example:
+   ```
+   shared_ptr<int> p(new int);
+   shared_ptr<void> q(p);
+   p = p;
+   q = p;
+   ```
+   both assignments may be no-ops. — end note]
+   4 Effects: Equivalent to shared_ptr(std::move(r)).swap(*this).
+   5 Returns: *this.
+   6 template <class Y, class D> shared_ptr& operator=(unique_ptr<Y, D>&& r);
+   7 Effects: Equivalent to shared_ptr(std::move(r)).swap(*this).
+      *this.

# 23.11.2.2.4 shared_ptr modifiers [util.smartptr.shared.mod]

+   void swap(shared_ptr& r) noexcept;
+   1 Effects: Exchanges the contents of *this and r.
+   void reset() noexcept;
+   2 Effects: Equivalent to shared_ptr().swap(*this).
+   template<class Y> void reset(Y* p);
+   3 Effects: Equivalent to shared_ptr(p).swap(*this).
+   template<class Y, class D> void reset(Y* p, D d);
+   4 Effects: Equivalent to shared_ptr(p, d).swap(*this).
+   template<class Y, class D, class A> void reset(Y* p, D d, A a);
+   5 Effects: Equivalent to shared_ptr(p, d, a).swap(*this).

# 23.11.2.2.5 shared_ptr observers [util.smartptr.shared.obs]

+   element_type* get() const noexcept;
+   1 Returns: The stored pointer.
+   T& operator*() const noexcept;
+   2 Requires: get() != 0.
+   3 Returns: *get().
+   4 Remarks: When T is an array type or cv void, it is unspecified whether this member function is declared. If it is declared, it is unspecified what its return type is, except that the declaration (although not necessarily the definition) of the function shall be well formed.