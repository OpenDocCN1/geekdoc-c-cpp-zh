```
template <typename T>
SuperSmartPointer<T>::~SuperSmartPointer()
{
    finalizePointer();
}

template<typename T>
void SuperSmartPointer<T>::initPointer(T* inPtr)
{
    mPtr = inPtr;
    if (sRefCountMap.find(mPtr) == sRefCountMap.end()) {
        sRefCountMap[mPtr] = 1;
    } else {
        sRefCountMap[mPtr]++;
    }
}

template<typename T>
void SuperSmartPointer<T>::finalizePointer()
{
    if (sRefCountMap.find(mPtr) == sRefCountMap.end()) {
        throw std::runtime_error("RROR: Missing entry in map!");
    }
    sRefCountMap[mPtr]--;
    if (sRefCountMap[mPtr] == 0) {
        // No more references to this object--delete it and remove from map
        sRefCountMap.erase(mPtr);
        delete mPtr;
        mPtr = nullptr;
    }
}

template <typename T>
const T* SuperSmartPointer<T>::operator->() const
{
    return mPtr;
}

template <typename T>
const T& SuperSmartPointer<T>::operator*() const
{
    return *mPtr;
}

template <typename T>
T* SuperSmartPointer<T>::operator->()
{
    return mPtr;
}

template <typename T>
T& SuperSmartPointer<T>::operator*()
{
    return *mPtr;
}
```

# Unit Testing the SuperSmartPointer

The Nothing class defined earlier can be employed for a simple unit test for SuperSmartPointer. One modification is needed to determine if the test passed or failed. Two static members are