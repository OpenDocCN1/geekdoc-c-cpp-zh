class is the same as the one used in Figure 12-23, when this class is used with the program in Figure 12-25, the output is identical to that shown in Figure 12-26.

```
class RangeException : public runtime_error
{
   private:
   int user;
   public:
   RangeException(int);
   int getUser();
   virtual const char* what() {
      return "Value is out of range";
   }
};
RangeException::RangeException(int user) :
   runtime_error("")
{
   this->user = user;
}
int RangeException::getUser()
{
   return user;
}
const char* RangeException::what()
{
   return "Value is out of range";
}
```

Figure 12-27 RangeException class with what() method that overrides parent's version

One advantage of overriding the what() function in your derived exception class is that you can customize the returned message based on current conditions. For example, in the RangeException class what() function, you could use an if statement to return different messages based on the current value of the user field.

# TWO TRUTHS AND A LIE: DERIVING YOUR OWN EXCEPTIONS FROM THE exception CLASS

+   1. You must inherit from the exception class when you create your own exceptions in C++.
+   2. When you extend an exception class, you can override an exception class's what() function with your own version.
+   3. The built-in what() function is a virtual function that returns a constant character pointer.

The false statement is #1. Although using the exception class as a base for inheritance for your own exceptions is not required in C++, derived exceptions are used throughout this book.