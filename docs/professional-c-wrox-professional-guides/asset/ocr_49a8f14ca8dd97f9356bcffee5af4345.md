Like template class method definitions, function template definitions (not just the prototypes) must be available to all source files that use them. Thus, you should put the definitions in header files if more than one source file uses them.

# Function Template Overloading and Specialization Together

It's possible to write both a specialized Find() function for char* and a stand-alone Find() function for char*s. The compiler always prefers the non-template function to a templatized version. However, if you specify the template instantiation explicitly, the compiler will be forced to use the template version:

```
char* word = "two";
char* arr[] = {"one", "two", "three", "four"};
size_t sizeArr = sizeof(arr) / sizeof(arr[0]);
size_t res;
res = Find<char*>(word, arr, sizeArr); // Calls the char* specialization of
// the template
res = Find(word, arr, sizeArr); // Calls the Find non-template function
```

Code snippet from FunctionTemplate/FindTemplateSpecialOverload.cpp

# Friend Function Templates of Class Templates

Function templates are useful when you want to overload operators in a class template. For example, you might want to overload the insertion operator (operator<<) for the Grid class template to stream a grid.

> If you are unfamiliar with the mechanics for overloading operator<<, consult Chapter 18 for details.

As discussed in Chapter 18, you can't make operator<< a member of the Grid class: It must be a stand-alone function template. The definition, which should go directly in Grid.h, looks as follows:

```
template <typename T>
ostream& operator<<(ostream& ostr, const Grid<T>& grid)
{
    for (size_t i = 0; i < grid.mHeight; i++) {
        for (size_t j = 0; j < grid.mWidth; j++) {
            // Add a tab between each element of a row.
            ostr << grid.mCells[i][j] << "\t";
        }
        ostr << std::endl; // Add a newline between each row.
    }
    return ostr;
}
```

Code snippet from FriendFunctionTemplatesGrid.h