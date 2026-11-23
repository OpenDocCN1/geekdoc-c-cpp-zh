# Explicitly Defaulted and Deleted Copy Constructor

You can explicitly default or delete a compiler generated copy constructor as follows:

```
SpreadsheetCell(const SpreadsheetCell& src) = default;
```

or

```
SpreadsheetCell(const SpreadsheetCell& src) = delete;
```

# Initializer-List Constructors

An initializer-list constructor is a constructor with std::initializer_list<T> as first argument, without any additional arguments or with additional arguments having default values. Before you can use the std::initializer_list<> template you need to include the <initializer_list> header. The following class demonstrates its use.

![](bbox=[0.085, 0.39, 0.135, 0.445])

```
class PointSequence
{
public:
    PointSequence(initializer_list<double> args)
    {
        if (args.size() % 2 != 0) {
            throw invalid_argument("initializer_list should "
                                   "contain even number of elements.");
        }
        for (auto iter = args.begin(); iter != args.end(); ++iter)
            mVecPoints.push_back(*iter);
    }
    void dumpPoints() const
    {
        for (auto citer = mVecPoints.cbegin();
             citer != mVecPoints.cend(); citer += 2) {
            cout << "(" << *citer << ", " << *(citer+1) << ")" << endl;
        }
    }
protected:
    vector<double> mVecPoints;
};
```

Code snippet from InitializerListCtor/InitializerListCtor.cpp

Inside the initializer-list constructor you can access the elements of the initializer-list by using iterators as shown in the previous example. Iterators are discussed in detail in Chapter 12. You can get the number of elements in the initializer-list with the size() method.