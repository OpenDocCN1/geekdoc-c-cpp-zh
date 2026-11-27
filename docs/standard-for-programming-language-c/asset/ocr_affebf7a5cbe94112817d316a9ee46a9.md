id() noexcept;

4 Effects: Constructs an object of type id.

5 Postconditions: The constructed object does not represent a thread of execution.

bool operator==(thread::id x, thread::id y) noexcept;

6 Returns: true only if x and y represent the same thread of execution or neither x nor y represents a thread of execution.

bool operator!=(thread::id x, thread::id y) noexcept;

7 Returns: !(x == y)

bool operator<(thread::id x, thread::id y) noexcept;

8 Returns: A value such that operator< is a total ordering as described in 25.7.

bool operator>(thread::id x, thread::id y) noexcept;

9 Returns: !(y < x).

bool operator<=(thread::id x, thread::id y) noexcept;

10 Returns: y < x.

bool operator>=(thread::id x, thread::id y) noexcept;

11 Returns: !(x < y).

template<class charT, class traits>
basic_ostream<charT, traits>& operator<<(basic_ostream<charT, traits>& out, thread::id id);

12 Effects: Inserts an unspecified text representation of id into out. For two objects of type thread::id x and y, if x == y the thread::id objects shall have the same text representation and if x != y the thread::id objects shall have distinct text representations.

13 Returns: out.

template <class hash<thread::id>;

14 The specialization is enabled: [20.14.15].

# 30.3.2.2 thread constructors [thread.thread.constr]

thread() noexcept;

1 Effects: Constructs a thread object that does not represent a thread of execution.

2 Postconditions: get_id() == id().

template<class F, class... Args> explicit thread(F&& f, Args&&... args);

3 Requires: F and each Ti in Args shall satisfy the MoveConstructible requirements. INVOKE (DECAY_COPY (std::forward<F>(f)), DECAY_COPY (std::forward<Args>(args))...) [20.14.3] shall be a valid expression.

4 Remarks: This constructor shall not participate in overload resolution if decay_t<F> is the same type as std::thread.

5 Effects: Constructs an object of type thread. The new thread of execution executes INVOKE (DECAY_COPY (std::forward<F>(f)), DECAY_COPY (std::forward<Args>(args))...) with the calls to DECAY_COPY being evaluated in the constructing thread. Any return value from this invocation is ignored.