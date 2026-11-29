![](bbox=[0.26, 0.105, 0.74, 0.31])

# Fig. 15.46 | Using the Reference Manager dialog to browse for a DLL. (Part 2 of 2.)

# Step 5: Using the Class—Deriving from a Base Form

Open the file that defines the new app's GUI and modify the line that defines the class to indicate that the app's Form should inherit from class VisualInheritanceBaseForm. The class-declaration line should now appear as follows:

```
```
public partial class VisualInheritanceTestForm :
    VisualInheritanceBase.VisualInheritanceBaseForm
```
```

Unless you specify namespace VisualInheritanceBase in a using directive, you must use the fully qualified name VisualInheritanceBase.VisualInheritanceBaseForm. In Design view, the new app's Form should now display the controls inherited from the base Form (Fig. 15.47). We can now add more components to the Form.

![](bbox=[0.35, 0.585, 0.65, 0.735])

# Fig. 15.47 | Form demonstrating visual inheritance.

# Class VisualInheritanceTestForm

Class VisualInheritanceTestForm (Fig. 15.48) is a derived class of VisualInheritanceBaseForm. The output illustrates the functionality of the program. The components, their layouts and the functionality of base class VisualInheritanceBaseForm (Fig. 15.45) are inherited by VisualInheritanceTestForm. We added an additional Button with text About this Program. When a user presses this Button, method aboutButton_Click (Fig. 15.48, lines 19–25) is invoked. This method displays another MessageBox providing different informative text (lines 21–24).