# The inheritance hierarchy for form control classes

![](bbox=[0.15, 0.12, 0.81, 0.64])

# Description

+   - The .NET Framework uses inheritance extensively in its own classes. For example, inheritance is used throughout the System::Windows::Forms namespace.
+   - All of the control classes are derived from a base Control class. This class provides properties and methods that all controls have in common, such as Tag and Text. Like all classes, the Control class is ultimately derived from System::Object.
+   - Some controls have an additional layer of inheritance. For example, the ListControl class provides features common to ListBox and ComboBox controls, such as the SelectedValue property.
+   - The fully qualified name of a class includes the name of the namespace that the class belongs to. For example, the fully qualified name for the ComboBox control is System::Windows::Forms::ComboBox.