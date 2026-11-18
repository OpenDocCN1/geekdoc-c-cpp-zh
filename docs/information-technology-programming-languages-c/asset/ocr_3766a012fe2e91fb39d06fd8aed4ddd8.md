void resize(size_type n);
Effects: As if by resize(n, charT()).

size_type capacity() const noexcept;
Returns: The size of the allocated storage in the string.

void reserve(size_type res_arg=0);
The member function reserve() is a directive that informs a basic_string object of a planned change in size, so that it can manage the storage allocation accordingly.
Effects: After reserve(), capacity() is greater or equal to the argument of reserve. [Note: Calling reserve() with a res_arg argument less than capacity() is in effect a non-binding shrink request. A call with res_arg <= size() is in effect a non-binding shrink-to-fit request. — end note]
Throws: length_error if res_arg > max_size().

void shrink_to_fit();
Effects: shrink_to_fit is a non-binding request to reduce capacity() to size(). [Note: The request is non-binding to allow latitude for implementation-specific optimizations. — end note] It does not increase capacity(), but may reduce capacity() by causing reallocation.
Complexity: Linear in the size of the sequence.
Remarks: Reallocation invalidates all the references, pointers, and iterators referring to the elements in the sequence as well as the past-the-end iterator. If no reallocation happens, they remain valid.

void clear() noexcept;
Effects: Behaves as if the function calls:
erase(begin(), end());

bool empty() const noexcept;
Returns: size() == 0.

# 24.3.2.5 basic_string element access [string.access]

const_reference operator[](size_type pos) const;
reference operator[](size_type pos);
Requires: pos < size().
Returns: *(begin() + pos) if pos < size(). Otherwise, returns a reference to an object of type charT with value charT(), where modifying the object to any value other than charT() leads to undefined behavior.
Throws: Nothing.
Complexity: Constant time.

const_reference at(size_type pos) const;
reference at(size_type pos);
Throws: out_of_range if pos >= size().
Returns: operator[](pos).

const charT& front() const;
charT& front();

277) reserve() uses allocator_traits<Allocator>::allocate() which may throw an appropriate exception.