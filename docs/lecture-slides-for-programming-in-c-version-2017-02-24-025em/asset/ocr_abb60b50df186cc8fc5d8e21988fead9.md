# Function Templates (Continued)

+   to explicitly identify particular instance of template, use syntax: function<parameters>

+   example:
+   for function template declaration:
+   template <class T> T max(T x, T y);
+   max<int> refers to int max(int, int)
+   max<double> refers to double max(double, double)

+   compiler only creates code for function template when it is instantiated (i.e., used)

+   therefore, definition of function template must be visible in place where it is instantiated

+   consequently, function template definitions usually appear in header file

+   template code only needs to pass basic syntax checks, unless actually instantiated