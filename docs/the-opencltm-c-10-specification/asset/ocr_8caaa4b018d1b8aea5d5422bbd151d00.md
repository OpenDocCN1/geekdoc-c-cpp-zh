```
```cpp
global_ptr operator--(int) noexcept;
local_ptr operator--(int) noexcept;
private_ptr operator--(int) noexcept;
constant_ptr operator--(int) noexcept;
```
```

Postfix decrement operator. Decrements the stored pointer by one.

```
```cpp
global_ptr &operator+=(difference_type r) noexcept;
local_ptr &operator+=(difference_type r) noexcept;
private_ptr &operator+=(difference_type r) noexcept;
constant_ptr &operator+=(difference_type r) noexcept;
```
```

Adds r to the stored pointer and returns *this.

```
```cpp
global_ptr &operator-=(difference_type r) noexcept;
local_ptr &operator-=(difference_type r) noexcept;
private_ptr &operator-=(difference_type r) noexcept;
constant_ptr &operator-=(difference_type r) noexcept;
```
```

Subtracts r to the stored pointer and returns *this.

```
```cpp
global_ptr operator+(difference_type r) noexcept;
local_ptr operator+(difference_type r) noexcept;
private_ptr operator+(difference_type r) noexcept;
constant_ptr operator+(difference_type r) noexcept;
```
```

Adds r to the stored pointer and returns the value *this has at the start of operator+.

```
```cpp
global_ptr operator-(difference_type r) noexcept;
local_ptr operator-(difference_type r) noexcept;
private_ptr operator-(difference_type r) noexcept;
constant_ptr operator-(difference_type r) noexcept;
```
```

Subtracts r to the stored pointer and returns the value *this has at the start of operator -.

# **Non-member functions**