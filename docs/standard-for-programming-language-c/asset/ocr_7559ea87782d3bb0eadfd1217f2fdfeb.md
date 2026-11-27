```
```cpp
namespace std {
	template <class T, class Container = deque<T>> class stack;
	template <class T, class Container>
	bool operator==(const stack<T, Container>& x, const stack<T, Container>& y);
	template <class T, class Container>
	bool operator!=(const stack<T, Container>& x, const stack<T, Container>& y);
	template <class T, class Container>
	bool operator<(const stack<T, Container>& x, const stack<T, Container>& y);
	template <class T, class Container>
	bool operator>(const stack<T, Container>& x, const stack<T, Container>& y);
	template <class T, class Container>
	bool operator<=(const stack<T, Container>& x, const stack<T, Container>& y);
	template <class T, class Container>
	bool operator>=(const stack<T, Container>& x, const stack<T, Container>& y);
	template <class T, class Container>
	void swap(stack<T, Container>& x, stack<T, Container>& y) noexcept(noexcept(x.swap(y)));
}
```
```

# ## 23.6.4 Class template queue

# ### 23.6.4.1 queue definition

1 Any sequence container supporting operations front(), back(), push_back() and pop_front() can be used to instantiate queue. In particular, list (23.3.10) and deque (23.3.8) can be used.

```
```cpp
namespace std {
	template <class T, class Container = deque<T>>
	class queue {
	public:
		using value_type = typename Container::value_type;
		using reference = typename Container::reference;
		using const_reference = typename Container::const_reference;
		using size_type = typename Container::size_type;
		using container_type = Container;

	protected:
		Container c;

	public:
		explicit queue(const Container&);
		explicit queue(Container&& = Container());
		template <class Alloc> explicit queue(const Alloc&);
		template <class Alloc> queue(const Container&, const Alloc&);
		template <class Alloc> queue(Container&&, const Alloc&);
		template <class Alloc> queue(queue&&, const Alloc&);
		template <class Alloc> queue(const queue&, const Alloc&);

		bool empty() const { return c.empty(); }
		size_type size() const { return c.size(); }
		reference front() { return c.front(); }
		const_reference front() const { return c.front(); }
		reference back() { return c.back(); }
		const_reference back() const { return c.back(); }
		void push(const value_type& x) { c.push_back(x); }
		void push(value_type&& x) { c.push_back(std::move(x)); }
		template <class... Args>
		reference emplace(Args&&... args) { return c.emplace_back(std::forward<Args>(args)...); }
}
```
```