```
directory_iterator& operator=(directory_iterator&& rhs) noexcept;
```

+   7 Effects: If *this and rhs are the same object, the member has no effect.
+   8 Postconditions: *this has the original value of rhs.
+   9 Returns: *this.

```
directory_iterator& operator++();
directory_iterator& increment(error_code& ec) noexcept;
```

+   10 Effects: As specified for the prefix increment operation of Input iterators (27.2.3).
+   11 Returns: *this.
+   12 Throws: As specified in 30.10.7.

# 30.10.13.2 directory_iterator non-member functions [fs.dir.itr.nonmembers]

1 These functions enable range access for directory_iterator.

```
directory_iterator begin(directory_iterator iter) noexcept;
```

+   2 Returns: iter.

```
directory_iterator end(const directory_iterator&) noexcept;
```

+   3 Returns: directory_iterator().

# 30.10.14 Class recursive_directory_iterator [fs.class.rec.dir.itr]

1 An object of type recursive_directory_iterator provides an iterator for a sequence of directory_entry elements representing the files in a directory or in an implementation-defined directory-like file type, and its sub-directories.

```
namespace std::filesystem {
class recursive_directory_iterator {
public:
using iterator_category = input_iterator_tag;
using value_type = directory_entry;
using difference_type = ptrdiff_t;
using pointer = const directory_entry*;
using reference = const directory_entry&;
// 30.10.14.1, constructors and destructor
recursive_directory_iterator() noexcept;
explicit recursive_directory_iterator(const path& p);
recursive_directory_iterator(const path& p, directory_options options);
recursive_directory_iterator(const path& p, directory_options options,
error_code& ec) noexcept;
recursive_directory_iterator(const path& p, error_code& ec) noexcept;
recursive_directory_iterator(const recursive_directory_iterator& rhs);
recursive_directory_iterator(recursive_directory_iterator&& rhs) noexcept;
~recursive_directory_iterator();
// 30.10.14.1, observers
directory_options options() const;
int depth() const;
bool recursion_pending() const;
const directory_entry& operator*() const;
const directory_entry* operator->() const;
```