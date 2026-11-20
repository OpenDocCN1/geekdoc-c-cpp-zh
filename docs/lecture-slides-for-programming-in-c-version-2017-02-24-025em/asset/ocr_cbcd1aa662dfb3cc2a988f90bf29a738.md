# Observers

| Member Name | Description |
| :--- | :--- |
| `get` | returns pointer to managed object |
| `use_count` | returns number of `shared_ptr` objects referring to same managed object |
| `unique` | checks if managed object is managed only by current `shared_ptr` instance |
| `operator bool` | checks if there is associated managed object |
| `owner_before` | provide owner-based ordering of shared pointers |

# Dereferencing/Subscripting

| Member Name | Description |
| :--- | :--- |
| `operator*` | dereference pointer to managed object |
| `operator->` | dereference pointer to managed object |
| `operator[]` | provide indexed access to managed array |