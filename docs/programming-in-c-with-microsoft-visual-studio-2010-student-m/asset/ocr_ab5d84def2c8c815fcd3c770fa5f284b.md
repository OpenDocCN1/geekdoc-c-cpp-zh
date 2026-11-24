+   c. Create a `TestResult` object called `selectedTestResult` and initialize it to the value of the `SelectedItem` property in the `testresults` list box.

Hint: The `SelectedItem` property of a `ListBox` control has the `object` type. You must cast this property to the appropriate type when you assign it to an enumeration variable.

Your code should resemble the following code example.

```
```
If (materials.SelectedIndex == -1 ||
    crosssections.SelectedIndex == -1 ||
    testresults.SelectedIndex == -1)
{
    return;
}

Material selectedMaterial = (Material)materials.SelectedItem;
CrossSection selectedCrossSection =
    (CrossSection)crosssections.SelectedItem;
TestResult selectedTestResult = (TestResult)testresults.SelectedItem;
...
```
```

# Task 4: Display the selection results

+   1. In the `selectionChanged` method, after the code that you added in the previous task, add a statement to create a new `StringBuilder` object named `selectionStringBuilder`.

Your code should resemble the following code example.

```
```
...
TestResult selectedTestResult = (TestResult)testresults.SelectedItem;
StringBuilder selectionStringBuilder = new StringBuilder();
...
```
```

+   2. Add a switch statement to evaluate the `selectedMaterial` variable. In the switch statement, add `case` statements for each potential value of the `Material` enumeration. In each `case` statement, add code to append the text "Material: `<selectedMaterial>`," to the `selectionStringBuilder` object. Substitute the text "`<selectedMaterial>`" in this string with the corresponding value for the `selectedMaterial` variable that is shown in the following table.