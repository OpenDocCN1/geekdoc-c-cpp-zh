# The validation controls on the Future Value form

![](bbox=[0.15, 0.11, 0.83, 0.46])

Required field validators

Range validators

# How to add a validator to a web form

+   - In either Design or Source view, move the insertion point to where you want the validator and double-click on the validator in the Validation group in the Toolbox. Or, drag the validator from the Toolbox to where you want it.
+   - In Source view, right-click, select Insert Snippet, select ASP.NET, and select the validator control that you want to insert.

# How to set the properties for a validation control

+   - In either Design or Source view, use the Properties window.
+   - In Source view, enter the properties for the validator with help from IntelliSense.

# Description

+   - You can use validation controls to test user entries and produce error messages. The validation is typically done when the focus leaves the control that's being validated and also when the user clicks on a button that has its CausesValidation property set to True.
+   - Each validation control is associated with a specific server control, but you can associate more than one validation control with the same server control.
+   - If the user's browser has JavaScript enabled, the validation controls work by running JavaScript in the browser. Then, if the validation fails, the page isn't posted back to the server, which saves a round trip. If the browser doesn't have JavaScript enabled, the validation is done on the server.