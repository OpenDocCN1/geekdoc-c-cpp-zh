```
class Nth { //function object that returns true for the nth call
private:
    int nth; //call for which to return true
    int count; //call counter
public:
    Nth (int n) : nth(n), count(0) {
    }
    bool operator() (int) {
        return ++count == nth;
    }
};
```

```
int main()
{
    list<int> coll = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
    PRINT_ELEMENTS(coll,"coll: ");

    //remove third element
    list<int>::iterator pos;
    pos = remove_if(coll.begin(), coll.end(), //range
                    Nth(3)); //remove criterion
    coll.erase(pos,coll.end());

    PRINT_ELEMENTS(coll,"3rd removed: ");
}
```

This program defines a function object Nth that yields true for the nth call. However, when passing it to remove_if(), an algorithm that removes all elements for which a unary predicate yields true (see Section 11.7.1, page 375), the result is a big surprise:

coll: 1 2 3 4 5 6 7 8 9 10
3rd removed: 1 2 4 5 7 8 9 10

Two elements, the third and sixth elements, are removed. This happens because the usual implementation of the algorithm copies the predicate internally during the algorithm:

```
template <typename ForwIter, typename Predicate>
ForwIter std::remove_if (ForwIter beg, ForwIter end,
                         Predicate op)
{
    beg = find_if(beg, end, op);
```