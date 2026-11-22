You can create a generic Array class with two private data members: a pointer to the beginning of the array, and an integer representing the size of the array. The public functions include a constructor and member functions that show every element in the Array, and show the first Array element only. Figure 11-24 contains the Array class definition.

```
template<class T>
class Array
{
    private:
        T *data; // T is the type of the array
        int size;
    public:
        Array(T *d, int s);
        void showList();
        void showFirst();
};

template<class T>
Array<T>::Array(T *d, int s)
{
    data = d;
    size = s;
}

template<class T>
void Array<T>::showList()
{
    cout << "Enter list: " << endl;
    for(int x = 0; x < size; ++x)
        cout << data[x] << endl;
    cout << "____________________" << endl;
}

template<class T>
void Array<T>::showFirst()
{
    cout << "First element is ";
    cout << data[0] << endl;
}
```

Figure 11-24 The Array class

The Array class constructor assigns the argument's array address to the Array class array address, and assigns the argument's array size to the Array class member size. For example, if an array of three integers is sent to the constructor, then the data pointer holds the address of the integer array, and the size variable holds 3.