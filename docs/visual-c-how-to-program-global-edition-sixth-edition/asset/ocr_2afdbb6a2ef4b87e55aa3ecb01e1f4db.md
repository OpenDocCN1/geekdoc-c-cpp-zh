# ## 7.4.1 Keyword static

Method Maximum's declaration begins with keyword static, which enables the Main method (another static method) to call Maximum as shown in line 19 without creating an object of class MaximumFinder and without qualifying the method name with the class name MaximumFinder—static methods in the same class can call each other directly.

# ## 7.4.2 Method Maximum

Consider the declaration of method Maximum (lines 26–43). Line 26 indicates that the method returns a double value, that the method's name is Maximum and that the method requires _three double_ parameters (x, y and z) to accomplish its task. When a method has more than one parameter, the parameters are specified as a _comma-separated list_. When Maximum is called in line 19, the parameter x is initialized with the value of the argument number1, the parameter y is initialized with the value of the argument number2 and the parameter z is initialized with the value of the argument number3. There must be one argument in the method call for each required parameter in the method declaration. Also, each argument must be _consistent_ with the type of the corresponding parameter. For example, a parameter of type double can receive values like 7.35 (a double), 22 (an int) or -0.03456 (a double), but not strings like "hello". Section 7.6 discusses the argument types that can be provided in a method call for each parameter of a simple type. Note the use of type double's Parse method in lines 12, 14 and 16 to convert into double values the strings typed by the user.

> Common Programming Error 7.2
> Declaring method parameters of the same type as double x, y instead of double x, double y is a syntax error—a type is required for each parameter in the parameter list.

# ### Logic of Determining the Maximum Value

To determine the maximum value, we begin with the assumption that parameter x contains the largest value, so line 28 declares local variable maximumValue and initializes it with the value of parameter x. Of course, it's possible that parameter y or z contains the largest value, so we must compare each of these values with maximumValue. The if statement at lines 31–34 determines whether y is greater than maximumValue. If so, line 33 assigns y to maximumValue. The if statement at lines 37–40 determines whether z is greater than maximumValue. If so, line 39 assigns z to maximumValue. At this point, the largest of the three values resides in maximumValue, so line 42 returns that value to line 19 where it's assigned to the variable result. When program control returns to the point in the app where Maximum was called, Maximum's parameters x, y and z are no longer accessible. Methods can return at most one value; the returned value can be a value type that contains one or more values (implemented as a struct; Section 10.13) or a reference to an object that contains one or more values.

# ## 7.4.3 Assembling strings with Concatenation

C# allows string objects to be created by assembling smaller strings into larger strings using operator + (or the compound assignment operator +=). This is known as string concatenation. When both operands of operator + are string objects, the + operator creates a new string object containing copies of the characters in its left operand followed by cop-