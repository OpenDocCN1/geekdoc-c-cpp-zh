```
bool operator<(const directory_entry& rhs) const noexcept;
33 Returns: pathobject < rhs.pathobject.
bool operator<=(const directory_entry& rhs) const noexcept;
34 Returns: pathobject <= rhs.pathobject.
bool operator> (const directory_entry& rhs) const noexcept;
35 Returns: pathobject > rhs.pathobject.
bool operator>=(const directory_entry& rhs) const noexcept;
36 Returns: pathobject >= rhs.pathobject.
```

# 30.10.13 Class directory_iterator

An object of type directory_iterator provides an iterator for a sequence of directory_entry elements representing the path and any cached attribute values (30.10.12) for each file in a directory or in an implementation-defined directory-like file. [ Note: For iteration into sub-directories, see class recursive_directory_iterator (30.10.14). — end note ]

```
namespace std::filesystem {
class directory_iterator {
public:
  using iterator_category = input_iterator_tag;
  using value_type        = directory_entry;
  using difference_type   = ptrdiff_t;
  using pointer           = const directory_entry*;
  using reference         = const directory_entry&;

// 30.10.13.1, member functions:
  directory_iterator() noexcept;
  explicit directory_iterator(const path& p);
  directory_iterator(const path& p, directory_options options);
  directory_iterator(const path& p, error_code& ec) noexcept;
  directory_iterator(const path& p, directory_options options,
                     error_code& ec) noexcept;
  error_code ec() noexcept;
  directory_iterator(const directory_iterator& rhs);
  directory_iterator(directory_iterator&& rhs) noexcept;
  ~directory_iterator();
  directory_iterator& operator=(const directory_iterator& rhs);
  directory_iterator& operator=(directory_iterator&& rhs) noexcept;

  const directory_entry& operator*() const;
  const directory_entry* operator->() const;
  directory_iterator&    increment(error_code& ec) noexcept;

  // other members as required by 27.2.3, input iterators
};
}
```

directory_iterator satisfies the requirements of an input iterator (27.2.3).

If an iterator of type directory_iterator reports an error or is advanced past the last directory element, that iterator shall become equal to the end iterator value. The directory_iterator default constructor shall create an iterator equal to the end iterator value, and this shall be the only valid iterator for the end iterator.