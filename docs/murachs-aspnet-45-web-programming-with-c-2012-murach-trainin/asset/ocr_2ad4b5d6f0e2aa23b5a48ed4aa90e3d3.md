# How to use the compare validator

Figure 7-5 shows how you use the compare validator. This validator lets you compare the value entered into an input control with a constant value or the value of another control. You can also use the compare validator to make sure that the value is a particular data type.

To define a compare validator, you use the four properties shown in this figure. To compare the input data with a constant value, you specify the value in the ValueToCompare property. Then, you set the Operator property to indicate the type of comparison you want to perform, and you set the Type property to the type of data you’re comparing.

The first example illustrates how this works. Here, the value entered into a text box is tested to be sure that it’s an integer that’s greater than zero. Then, if the user enters a value that isn’t an integer, or if the user enters an integer that isn’t greater than zero, the error message will be displayed.

To test for just a data type, you set the Type property to the type of data you’re testing for, and you set the Operator property to DataTypeCheck. This is illustrated by the second example. Here, the value entered into a text box is tested to be sure that it’s an integer.

The third example shows how to compare the value of an input control with the value of another control. To do that, you set the Operator and Type properties just as you do when you compare an input value with a constant. Instead of setting the ValueToCompare property, however, you set the ControlToCompare property to the ID of the control whose value you want to compare. This example tests that a date that’s entered into one text box is after the date entered into another text box.

When you work with compare validators, you should know that if the user doesn’t enter a value into a control, the control will pass the test of its compare validator. Because of that, you must use a required field validator along with the compare validator if you want to be sure that the user enters a value into a control.

You should also realize that if you compare the value of a control against the value of another control, the validation test will pass if the user doesn’t enter a value into the other control or the value of the other control can’t be converted to the correct type. To avoid that problem, you’ll want to be sure that the other control is also validated properly.