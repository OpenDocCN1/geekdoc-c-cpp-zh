```
} else {
    size_t len = strlen(inElem) + 1;
    mCells[x] [y] = new char[len];
    strcpy(mCells[x] [y], inElem, len);
}

char* Grid<char*>::getElementAt(size_t x, size_t y) const
{
    if (mCells[x] [y] == nullptr) {
        return nullptr;
    }
    size_t len = strlen(mCells[x] [y]) + 1;
    char* ret = new char[len];
    strcpy(ret, mCells[x] [y], len);
    return ret;
}
```

Code snippet from GridSpecialization/GridString.b

getElementAt() returns a deep copy of the string, so you don't need an overload that returns a const char*. However, since it does return a deep copy, the caller is responsible to free the memory returned by getElementAt() with delete[].

This section discussed how to use template class specialization. It allows you to write a special implementation for a template with the template types replaced by specific types. The next chapter continues the discussion of specialization with a more advanced feature called partial specialization.

# Subclassing Template Classes

You can write subclasses of template classes. If the subclass inherits from the template itself, it must be a template as well. Alternatively, you can write a subclass to inherit from a specific instantiation of the template class, in which case your subclass does not need to be a template. As an example of the former, suppose you decide that the generic Grid class doesn't provide enough functionality to use as a game board. Specifically, you would like to add a move() method to the game board that moves a piece from one location on the board to another. Here is the class definition for the GameBoard template:

![](bbox=[0.05, 0.72, 0.09, 0.78])

```
template <typename T>
class GameBoard : public Grid<T>
{
    public:
        GameBoard(size_t inWidth = Grid<T>::kDefaultWidth,
                  size_t inHeight = Grid<T>::kDefaultHeight);
        void move(size_t xSrc, size_t ySrc, size_t xDest, size_t yDest);
};
```

Code snippet from GridSubclass/GameBoard.h