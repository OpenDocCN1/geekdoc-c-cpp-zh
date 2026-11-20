maximum number of input values. This technique makes a program flexible in the amount of information that it can handle. Of course, all the program code must be written taking account of the array dimensions, or of any other parameters specified by `const` variables. This presents little difficulty in practice, so there’s no reason not to adopt this approach. You’ll see later how to allocate memory as the program executes, so that you don’t need to fix the memory for data storage in advance.

# Entering the Data

The data values are read in the `while` loop. Because the loop variable `count` can run from 0 to `MAX - 1`, the user cannot enter more values than the array can handle. You initialize `count` and `indicator` to 0 and `'y'` respectively, so the `while` loop is entered at least once. There’s a prompt for each input value and the value is read into the appropriate array element. The element used to store a particular value is determined by `count`, which is 0 for the first input. The array element is specified in the `cin` statement by using `count` as an index, and `count` is then incremented, ready for the next value.

After you enter each value, the program prompts for confirmation that another value is to be entered. The character entered is read into `indicator` and tested in the loop condition. The loop will terminate unless `'y'` or `'Y'` is entered and `count` is less than the specified maximum value, `MAX`.

After the input loop ends (by whatever means), `count` contains one more than the index of the last element entered in each array. (Remember, we increment it after you enter each value.) This is checked to verify that at least two pairs of values were entered. If this wasn’t the case, the program ends with a suitable message because two odometer values are needed to calculate a mileage value.

# Producing the Results

The output is generated in the `for` loop. The control variable `i` runs from 1 to `count-1`, allowing mileage to be calculated as the difference between the current element, `miles[i]`, and the previous element, `miles[i - 1]`. An index value can be any expression evaluating to an integer that represents a legal index for the array in question, which is a value from 0 to one less than the number of elements in the array.

If the value of an index is outside the range of the array elements, you will reference a spurious location that may contain other data, garbage, or even program code. If the reference to such an element is in an expression, you will use some arbitrary value in the calculation, which certainly produces a result that you did not intend. If you are storing a result in an array element using an illegal index, you will overwrite whatever happens to be in that location. When this is part of your program code, the results are catastrophic. If you use illegal index values, there are no warnings produced, either by the compiler or at run time. The only way to guard against this is to code your program to prevent it from happening.

![](bbox=[0.19, 0.76, 0.88, 0.95])