| Function | Description |
| :--- | :--- |
| setf() | This function is used to set a specified stream format flags. It uses different flags constants to format the output stream. Following are the two general declarations of this function:

long setf(long flags_constant, long field_bitmask);
long setf(long flags_constant);

The first declaration takes two arguments. The first argument flags_constant indicates the flags constant value defined as member data in the ios class. The second argument of this function field_bitmask indicates the bit mask of the flags constant. The bit mask constant values will be covered in details later in this chapter. The second declaration of setf function takes a single argument flags_constant. It is generally used to set unary format flags for example, boolalpha, showbase, showpoint, showpos, skipws, unitbuf, and uppercase. |
| unsetf() | This function is used to clear the specific format flags previously defined using the setf( ) function. Following is its general declaration:

long unsetf(long bitmask);

The argument bitmask indicates the flags to be cleared. |
| precision() | This function is used to set the floating-point precision and returns the previous and the current floating-point precision setting. Precision means number of digits after the decimal point in a float value. If we want to display the number of digits after the decimal point then we set its quantity using this function. For example if we want to display four digits after the decimal point then we set the floating-point precision as 4, similarly if we want to display two digits after the decimal point then we set the floating-point precision 2. Following are the two declarations of this function: |