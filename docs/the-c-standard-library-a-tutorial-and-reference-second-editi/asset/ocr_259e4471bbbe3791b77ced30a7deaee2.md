Note that using shared_ptr<> makes things significantly more complicated. For example, find() for sets, which looks for elements that have an equal value, will now compare the internal pointers returned by new:

```
allItems.find(ItemPtr(new Item("Pizza", 2.22))) // can't be successful
```

So, you have to use the find_if() algorithm here.

If you call an auxiliary function that saves one element of the collections (an ItemTp) somewhere else, the value to which it refers stays valid even if the collections get destroyed or all their elements are removed.

# Using the Reference Wrapper

If it is guaranteed that the elements referred to in a container exist as long as the container exists, another approach is possible: using class reference_wrapper<> (see Section 5.4.3, page 132).

For example, the following is possible, using class Item as introduced in the previous example:

```
std::vector<std::reference_wrapper<Item>> books; // elements are references
```

```
Item f("Faust",12.99);
books.push_back(f); // insert book by reference
```

```
// print books:
for (const auto& book : books) {
 std::cout << book.get().getName() << ": "
 << book.get().getPrice() << std::endl;
}
```

```
f.setPrice(9.99); // modify book outside the containers
```

```
std::cout << books[0].get().getPrice() << std::endl; // print price of first book
```

```
// print books using type of the elements (no get() necessary):
for (const Item& book : books) {
 std::cout << book.getName() << ": " << book.getPrice() << std::endl;
}
```

The advantage is that no pointer syntax is required. This, however, is also a risk because it's not obvious that references are used here.

Note that the following declaration isn't possible:

```
vector<Item&> books;
```

Note also that class reference_wrapper<> provides a conversion operator to T& so that the range-based for loop can be declared dealing with elements of type Item&. However, for a direct call of a member function for the first element, get() is necessary.

The program has following output (see cont/refwrap1.cpp for the complete example):

```
Faust: 12.99
9.99
Faust: 9.99
```