```
class X {
    protected: double x;
    public:
        X ( ) { x = 0; }
        void updateX (double a) { x = a; }
        double retrieveX ( ) { return x; }
};
class Y : public X {
    private: double x;
    public:
        Y ( ) { x = 0; }
        void updateY (double a) { x = a; }
        double retrieveY ( ) { return x; }
};
```

If an object a of class Y is declared in invoking code, using the default constructor of the Y class, the data member x of the Y class will be initialized to 0. However, the data member x of the X class will be initialized, but it will no longer be available to the methods of the Y class because it is invisible through the class Y. The data member x in the class X has been hidden by the data member x in the class Y. In order to access the data member x of the X class, we may provide two new accessor methods of the Y class which use the double-colon (::) class scope operator to access that x as follows.

```
void updateXthruY (double a) { X::x = a; }
double retrieveXthruY ( ) { return X::x; }
```

The data member x of the X class can now be accessed by client code using these two methods on behalf of an object a of the class Y. Likewise, data member x of the class Y is accessed in this example below. We observe that the data member x from the class X has a value of 5, whereas the data member x of the class Y has a value of 0.

```
Y a;
double m = 5;
```