the assignment, but any other name could have been used.

```
void Matrix::operator=(const Matrix& right)
{
   if (this != &right) // avoid self assignment
   {
      // Avoid memory leaks
      delete [] aptr;
      aptr = 0;

      // Copy the object
      arraySize = right.arraySize;
      aptr = new double [arraySize];
      for(int count = 0; count < arraySize; count++)
         aptr[count] = right.aptr[count];
   }
}
```

In general, the assignment operator should be overloaded whenever a nondefault copy constructor is used. In particular, classes allocating dynamic memory to a point member object should overload the assignment copy constructor and should define both a copy constructor and an overloaded assignment operator. In addition, they should also provide a destructor to deallocate the storage allocated in the constructor.

The class NumberArray, with modifications to include both a copy constructor and an overloaded assignment operator, is demonstrated in Program 11-9.

# Program 11-9