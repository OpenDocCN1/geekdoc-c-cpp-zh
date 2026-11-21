# # How to use the required field validator

To use the required field validator, you set the properties shown in the table at the top of figure 2-12. These are the properties that are used by all the validators.

To start, you associate the validation control with a specific input control on the form through its ControlToValidate property. Then, when the user clicks on a button whose CausesValidation property is set to True, the validator checks whether a value has been entered into the input control. If not, the message in the ErrorMessage property is displayed. The error message is also displayed if the user clears the value in the input control and then moves the focus to another control.

The Display property of the validation control determines how the message in the ErrorMessage property is displayed. When you use flow layout, Dynamic usually works the best for this property. However, if you use a validation summary control, as explained in chapter 7, you can change this property to None.

If you look at the aspx code in this figure, you can see how the properties are set for a required field validator that validates the text box with txtInterestRate as its ID. Here, the ForeColor property of the required field validator is set to “Red” so the error message will be displayed in that color. In the next chapter, you’ll learn how to use CSS to get the same result.

# # How to use the range validator

The range validator lets you set the valid range for an input value. To use this control, you set the properties in the first table in this figure, plus the properties in the second table. In particular, you set the minimum and maximum values for an input value.

The aspx code in this figure also shows how the properties are set for the range validator for the text box with txtInterestRate as its ID. For this to work correctly, you must set the Type property to the type of data that you’re testing. Because the interest rate entry can have decimal positions, for example, the Type property for its range validator is set to Double. In contrast, because a year entry should be a whole number, the Type property for its range validator should be set to Integer.