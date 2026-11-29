# pipe::reservation::write

```
bool pipe::reservation::write(uint index, const T& ref) noexcept;
```

Write packet specified by ref to the reserved area of the pipe referred to by index.

The reserved pipe entries are referred to by indices that go from 0 ... num_packets - 1.

Returns true if write is successful and false otherwise.

# pipe::reservation::commit

```
void pipe::reservation::commit() const noexcept;
void pipe::reservation::commit() noexcept;
```

Indicates that all reads/writes to num_packets associated with reservation are completed.

# pipe::reservation::is_valid

```
bool pipe::reservation::is_valid();
```

Return true if reservation is a valid reservation and false otherwise.

# pipe::reservation::operator bool

```
explicit pipe::reservation::operator bool() const noexcept;
```

Return true if reservation is a valid reservation and false otherwise.

# 3.12.5. pipe_storage class

The lifetime of pipe_storage objects is the same as a program where they were declared. The variables of such type are not shared across devices.

N in the pipe_storage template class specifies the maximum number of packets which can be held by an object.