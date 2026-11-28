
```cpp
void setName (const std::string& n) {
    name = n;
}
float getPrice () const {
    return price;
}
float setPrice (float p) {
    price = p;
}
};

template <typename Coll>
void printItems (const std::string& msg, const Coll& coll)
{
    std::cout << msg << std::endl;
    for (const auto& elem : coll) {
        std::cout << ' ' << elem->getName() << ": "
                  << elem->getPrice() << std::endl;
    }
}

int main()
{
    using namespace std;

    //two different collections sharing Items
    typedef shared_ptr<Item> ItemPtr;
    set<ItemPtr> allItems;
    deque<ItemPtr> bestsellers;

    //insert objects into the collections
    //- bestsellers are in both collections
    bestsellers = { ItemPtr(new Item("Kong Yize",20.10)),
                    ItemPtr(new Item("A Midsummer Night's Dream",14.99)),
                    ItemPtr(new Item("The Maltese Falcon",9.88)) };
    allItems = { ItemPtr(new Item("Water",0.44)),
                 ItemPtr(new Item("Pizza",2.22)) };
    allItems.insert(bestsellers.begin(),bestsellers.end());

    //print contents of both collections
    printItems ("bestsellers", bestsellers);
    printItems ("all", allItems);
    cout << endl;
}
```

```cpp
// double price of bestsellers
for_each (bestsellers.begin(), bestsellers.end(),
          [] (shared_ptr<Item>& elem){
            elem->setPrice(elem->getPrice() * 2);
          });

// replace second bestseller by first item with name "Pizza"
bestsellers[1] = *(find_if(allItems.begin(), allItems.end(),
                [] (shared_ptr<Item> elem){
                    return elem->getName() == "Pizza";
                }));

// set price of first bestseller
bestsellers[0]->setPrice(44.77);

// print contents of both collections
printItems ("bestsellers:", bestsellers);
printItems ("all:", allItems);
}
```

The program has the following output:

```
bestsellers:
Kong Yize: 20.1
A Midsummer Night's Dream: 14.99
The Maltese Falcon: 9.88
all:
Kong Yize: 20.1
A Midsummer Night's Dream: 14.99
The Maltese Falcon: 9.88
Water: 0.44
Pizza: 2.22

bestsellers:
Kong Yize: 44.77
Pizza: 2.22
The Maltese Falcon: 19.76
all:
Kong Yize: 44.77
A Midsummer Night's Dream: 29.98
The Maltese Falcon: 19.76
Water: 0.44

Pizza: 2.22
```

Note that using shared_ptr<> makes things significantly more complicated. For example, find() for sets, which looks for elements that have an equal value, will now compare the internal pointers returned by new:

```
allItems.find(ItemPtr(new Item("Pizza", 2.22)))  // can't be successful
```

So, you have to use the find_if() algorithm here.

If you call an auxiliary function that saves one element of the collections (an ItemPtr) somewhere else, the value to which it refers stays valid even if the collections get destroyed or all their elements are removed.

## Using the Reference Wrapper

If it is guaranteed that the elements referred to in a container exist as long as the container exists, another approach is possible: using class reference_wrapper<> (see Section 5.4.3, page 132). For example, the following is possible, using class Item as introduced in the previous example:

```
std::vector<std::reference_wrapper<Item>> books;  // elements are references
```

```
Item f("Faust",12.99);
books.push_back(f);      // insert book by reference

// print books:
for (const auto& book : books) {
    std::cout << book.get().getName() << ": "
              << book.get().getPrice() << std::endl;
}

f.setPrice(9.99);        // modify book outside the containers
std::cout << books[0].get().getPrice() << std::endl; // print price of first book

// print books using type of the elements (no get() necessary):
for (const Item& book : books) {
    std::cout << book.getName() << ": " << book.getPrice() << std::endl;
}
```

The advantage is that no pointer syntax is required. This, however, is also a risk because it’s not obvious that references are used here.

Note that the following declaration isn’t possible:

```
vector<Item&> books;
```

Note also that class reference_wrapper<> provides a conversion operator to T& so that the range-based for loop can be declared dealing with elements of type Item&. However, for a direct call of a member function for the first element, get() is necessary.

The program has following output (see cont/rewrap1.cpp for the complete example):

```
Faust: 12.99
9.99
Faust:  9.99
```

## 7.12 When to Use Which Container

The C++ standard library provides different container types with different abilities. The question now is: When do you use which container type? Table 7.57 provides an overview. However, it contains general statements that might not fit in reality. For example, if you manage only a few elements, you can ignore the complexity because short element processing with linear complexity is better than long element processing with logarithmic complexity (in practice, “few” might become very large here).

As a supplement to the table, the following rules of thumb might help:

- By default, you should use a vector. It has the simplest internal data structure and provides random access. Thus, data access is convenient and flexible, and data processing is often fast enough.

- If you insert and/or remove elements often at the beginning and the end of a sequence, you should use a deque. You should also use a deque if it is important that the amount of internal memory used by the container shrinks when elements are removed. Also, because a vector usually uses one block of memory for its elements, a deque might be able to contain more elements because it uses several blocks.

- If you insert, remove, and move elements often in the middle of a container, consider using a list. Lists provide special member functions to move elements from one container to another in constant time. Note, however, that because a list provides no random access, you might suffer significant performance penalties on access to elements inside the list if you have only the beginning of the list.

Like all node-based containers, a list doesn't invalidate iterators that refer to elements, as long as those elements are part of the container. Vectors invalidate all their iterators, pointers, and references whenever they exceed their capacity and part of their iterators, pointers, and references on insertions and deletions. Deques invalidate iterators, pointers, and references when they change their size, respectively.

- If you need a container that handles exceptions so that each operation either succeeds or has no effect, you should use either a list (without calling assignment operations or sort() and, if comparing the elements may throw, without calling merge(), remove(), remove_if(), and unique(); see Section 7.5.3, page 296) or an associative unordered container (without calling the multiple-element insert operations and, if copying/assigning the comparison criterion may throw, without calling swap() or erase()). See Section 6.12.2, page 248, for a general discussion of exception handling in the STL.

- If you often need to search for elements according to a certain criterion, use an unordered set or multiset that hashes according to this criterion. However, hash containers have no ordering, so if you need to rely on element order, you should use a set or a multiset that sorts elements according to the search criterion.

- To process key/value pairs, use an unordered (multi)map or, if the element order matters, a (multi)map.

- If you need an associative array, use an unordered map or, if the element order matters, a map.

- If you need a dictionary, use an unordered multimap or, if the element order matters, a multimap.

| | Array | Vector | Deque | List | Forward List | Associative Containers | Unordered Containers |
|---|---|---|---|---|---|---|---|
| Available since | TR1 | C++98 | C++98 | C++98 | C++11 | C++98 | TR1 |
| Typical internal data structure | Static array | Dynamic array | Array of arrays | Doubly linked list | Singly linked list | Binary tree | Hash table |
| Element type | Value | Value | Value | Value | Value | Set: value Map: key/value | Set: value Map: key/value |
| Duplicates allowed | Yes | Yes | Yes | Yes | Yes | Only multiset or multimap | Only multiset or multimap |
| Iterator category | Random access | Random access | Random access | Bidirectional | Forward | Bidirectional (element/key constant) | Forward (element/key constant) |
| Growing/shrinking | Never | At one end | At both ends | Everywhere | Everywhere | Everywhere | Everywhere |
| Random access available | Yes | Yes | Yes | No | No | No | Almost |
| Search/find elements | Slow | Slow | Slow | Very slow | Very slow | Fast | Very fast |
| Inserting/removing elements invalidates iterators | — | On reallocation | Always | Never | Never | Never | On rehashing |
| Inserting/removing references, pointers | — | On reallocation | Always | Never | Never | Never | Never |
| Allows memory reservation | — | Yes | No | — | — | — | Yes (buckets) |
| Frees memory for removed elements | — | Only with shrink_to_fit() | Sometimes | Always | Always | Always | Sometimes |
| Transaction safe (success or no effect) | No | Push/pop at the end | Push/pop at the beginning and end | All insertions and all erasures | All insertions and all erasures | Single-element insertions and all erasures if comparing doesn't throw | Single-element insertions and all erasures if hashing and comparing don't throw |

## Table 7.57. Overview of Container Abilities
