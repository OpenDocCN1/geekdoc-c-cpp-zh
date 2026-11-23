
Although the specialized find() function could take just char* instead of char** as its first parameter, it's best to keep the arguments parallel to the non-specialized version of the function for the deduction rules to function properly.

You can use the specialization as follows:

```cpp
char * word = "two";
char* arr[] = {"one", "two", "three", "four"};
size_t sizeArr = sizeof(arr) / sizeof(arr[0]);
size_t res;
res = Find<char*>(word, arr, sizeArr); // Calls the char* specialization
res = Find(word, arr, sizeArr); // Calls the char* specialization
```

Code snippet from FunctionTemplate\FindTemplateSpecialization.cpp

## Function Template Overloading

You can also overload template functions with non-template functions. For example, instead of writing a Find() template specialization for char*, you could write a non-template Find() function that works on char*s:

```cpp
size_t Find(char* value, char** arr, size_t size)
{
    cout << "overload:" << endl;
    for (size_t i = 0; i < size; i++) {
        if (strcmp(arr[i], value) == 0) {
            return i; // Found it; return the index
        }
    }
    return NOT_FOUND; // Failed to find it; return NOT_FOUND
}
```

Code snippet from FunctionTemplate\FindTemplateOverload.cpp

This function is identical in behavior to the specialized version in the previous section. However, the rules for when it is called are different:

```cpp
char * word = "two";
char* arr[] = {"one", "two", "three", "four"};
size_t sizeArr = sizeof(arr) / sizeof(arr[0]);
size_t res;
res = Find<char*>(word, arr, sizeArr); // Calls the Find template with T=char*
res = Find(word, arr, sizeArr); // Calls the Find non-template function!
```

Code snippet from FunctionTemplate\FindTemplateOverload.cpp

Thus, if you want your function to work both when char* is explicitly specified and via deduction when it is not, you should write a specialized template version instead of a non-template, overloaded version.

Like template class method definitions, function template definitions (not just the prototypes) must be available to all source files that use them. Thus, you should put the definitions in header files if more than one source file uses them.

## Function Template Overloading and Specialization Together

It's possible to write both a specialized Find() function for char* and a stand-alone Find() function for char*s. The compiler always prefers the non-template function to a templatized version. However, if you specify the template instantiation explicitly, the compiler will be forced to use the template version:

```cpp
char* word = "two";
char* arr[] = {"one", "two", "three", "four"};
size_t sizeArr = sizeof(arr) / sizeof(arr[0]);
size_t res;
res = Find<char*>(word, arr, sizeArr); // Calls the char* specialization of
// the template
res = Find(word, arr, sizeArr); // Calls the Find non-template function
```

Code snippet from FunctionTemplate/FindTemplateSpecialOverload.cpp

## Friend Function Templates of Class Templates

Function templates are useful when you want to overload operators in a class template. For example, you might want to overload the insertion operator (operator<<) for the Grid class template to stream a grid.

> If you are unfamiliar with the mechanics for overloading operator<<, consult Chapter 18 for details.

As discussed in Chapter 18, you can't make operator<< a member of the Grid class: It must be a stand-alone function template. The definition, which should go directly in Grid.h, looks as follows:

```cpp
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

This function template will work on any Grid, as long as there is an insertion operator for the elements of the grid. The only problem is that operator<< accesses protected members of the Grid class. Therefore, it must be a friend of the Grid class. However, both the Grid class and the operator<< are templates. What you really want is for each instantiation of operator<< for a particular type T to be a friend of the Grid template instantiation for that type. The syntax looks like this:

![](img/54b594caaf7430c479dc1b5dd490a4e6_745_0.png)

```cpp
// Forward declare Grid template.
template <typename T> class Grid;

// Prototype for templatized operator<<.
template<typename T>
ostream& operator<<(ostream& ostr, const Grid<T>& grid);

template <typename T>
class Grid
{
public:
    // Omitted for brevity
    friend ostream& operator<< <T>(ostream& ostr, const Grid<T>& grid);
    // Omitted for brevity
};
```

Code snippet from FriendFunctionTemplates/Grid.h

This friend declaration is tricky: You’re saying that, for an instance of the template with type T, the T instantiation of operator<< is a friend. In other words, there is a one-to-one mapping of friends between the class instantiations and the function instantiations. Note particularly the explicit template specification <T> on operator<< (the space after operator<< is optional, but in the interest of readability it should always be there). This syntax tells the compiler that operator<< is itself a template.

## SUMMARY

This chapter started a discussion on using templates for generic programming. You saw the syntax on how to write templates and examples where templates are really useful. It explained how to write class templates, how to organize your code in different files, how to use template parameters, and how to specialize methods of a class. It further discussed how to use template class specialization to write special implementations of a template where the template types are replaced with specific types. The chapter finished with an explanation of function templates.

The next chapter continues the discussion on templates with some more advanced features such as variadic templates and metaprogramming.

## Advanced Templates

### WHAT'S IN THIS CHAPTER?

- What the details are of the different kinds of template parameters
- How to use partial specialization
- How to write recursive templates
- How to write type-safe variable arguments functions using variadic templates
- What metaprogramming is and how to use it

The previous chapter covered the most widely used features of class and function templates. If you are interested in only a basic knowledge of templates so that you can better understand how the STL works, or perhaps write your own simple classes, you can skip this chapter on advanced templates. However, if templates interest you and you want to uncover their full power, continue reading this chapter to learn about some of the more obscure, but fascinating, details.

### MORE ABOUT TEMPLATE PARAMETERS

There are actually three kinds of template parameters: type, non-type, and template template (no, you're not seeing double: that really is the name). You've seen examples of type and non-type parameters in the previous chapter, but not template template parameters yet. There are also some tricky aspects to both type and non-type parameters that are not covered in the previous chapter.

### More about Template Type Parameters

Type parameters to templates are the main purpose of templates. You can declare as many type parameters as you want. For example, you could add to the grid template a second type parameter specifying another templatized class container on which to build the grid. The standard template library defines several templatized container classes, including vector and deque, which are introduced in Chapter 12. In your original grid class you might want to have an array of vectors or an array of deques instead of just an array of arrays. With another template type parameter, you can allow the user to specify whether she wants the underlying container to be a vector or a deque. Here is the class definition with the additional template parameter:

![](img/54b594caaf7430c479dc1b5dd490a4e6_747_0.png)

```cpp
template <typename T, typename Container>
class Grid
{
public:
    Grid(size_t inWidth = kDefaultWidth,
         size_t inHeight = kDefaultHeight);
    Grid(const Grid<T, Container>& src);
    virtual ~Grid();
    Grid<T, Container>& operator=(const Grid<T, Container>& rhs);
    void setElementAt(size_t x, size_t y, const T& inElem);
    T& getElementAt(size_t x, size_t y);
    const T& getElementAt(size_t x, size_t y) const;
    size_t getHeight() const { return mHeight; }
    size_t getWidth() const { return mWidth; }
    static const size_t kDefaultWidth = 10;
    static const size_t kDefaultHeight = 10;
protected:
    void copyFrom(const Grid<T, Container>& src);
    Container* mCells;
    size_t mWidth, mHeight;
};
```

Code snippet from GridTemplateContainer/Grid.h

This template now has two parameters: T and Container. Thus, wherever you previously referred to Grid<> you must now refer to Grid<T, Container> to specify both template parameters. The only other change is that mCells is now a pointer to a dynamically allocated array of Containers instead of a pointer to a dynamically allocated two-dimensional array of T elements.

Here is the constructor definition. It assumes that the Container has a resize() method. If you try to instantiate this template by specifying a type that has no resize() method, the compiler will generate an error:

![](img/54b594caaf7430c479dc1b5dd490a4e6_747_1.png)

```cpp
template <typename T, typename Container>
Grid<T, Container>::Grid(size_t inWidth, size_t inHeight) :
    mWidth(inWidth), mHeight(inHeight)
{
    // Dynamically allocate the array of mWidth containers
    mCells = new Container[mWidth];
    for (size_t i = 0; i < mWidth; i++) {
        // Resize each container so that it can hold mHeight elements.
        mCells[i].resize(mHeight);
    }
}
```

Code snippet from GridTemplateContainer/Grid.h
