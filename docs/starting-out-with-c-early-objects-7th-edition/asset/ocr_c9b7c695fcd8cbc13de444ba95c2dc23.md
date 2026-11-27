Before focusing on the overloaded operator, let's look at the constructors and the destructor. The code for the first constructor is

```
IntArray::IntArray(int)
{
    mData = new int[0];
    assert(mData != NULL);
    for (int count = 0; count < mMaxSize; count++)
        mData[count] = 0;
}
```

When an instance of the class is defined, the number of elements of the array is to have is passed into the constructor's parameter. This value is copied to the arraySize member, then used to dynamically allocate enough memory for the array. The constructor's final step is to store zeros in all of the array's elements:

```
IntArray::IntArray(int count)
{
    mMaxSize = count;
    mData = new int[count];
    assert(mData != NULL);
    for(int count = 0; count < mMaxSize; count++)
        mData[count] = 0;
}
```

The class also has a copy constructor, which is used when a class object is initialized with another object's data:

```
IntArray::IntArray(const IntArray& rhs)
{
    mMaxSize = rhs.mMaxSize;
    mData = new int[mMaxSize];
    assert(mData != NULL);
    for(int count = 0; count < mMaxSize; count++)
        mData[count] = rhs.mData[count];
}
```

A reference to the initializing object is passed into the parameter rhs. Once the memory is successfully allocated for the array, the constructor copies all the values in rhs's array into the calling object's array.

The destructor simply frees the memory allocated by the class's constructors. First, however, it checks the value in mMaxSize to be sure the array has at least one element:

```
IntArray::~IntArray()
{
    if (mMaxSize > 0)
```