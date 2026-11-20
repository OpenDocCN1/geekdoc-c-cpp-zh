# # Optional Value Example

+   - consider container class called `optval` that can hold optional value

+   - class templated on type `T` of optional value

+   - container object in one of two states:

+     - holding value of type `T`

+     - not holding any value

+   - can query if container is holding value, and if so, access held value

+   - somewhat similar in spirit to `std::optional`

+   - want to store object of type `T` *in optval object itself*

+   - no memory allocation required

+   - example demonstrates use of placement new (to construct object at particular place in memory) and direct invocation of destructor