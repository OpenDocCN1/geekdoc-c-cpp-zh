![](bbox=[0.206, 0.106, 0.584, 0.396])

Unlike Width and Height, the Fill property value is not a string. Therefore, in the XAML code in Figure 18-14, property element syntax is used to assign a value to the Fill property. Many properties in XAML are simple strings, but when they are not, you use property element syntax, which starts with the type name of the class, a dot, and the property, all within a pair of angle brackets; for example, <Ellipse.Fill>. Then, an object is defined, such as a SolidColorBrush. The property assignment ends with a closing tag, such as </Ellipse.Fill>. In Figure 18-14, property element syntax also is used for the SolidColorBrush.Color assignment.

Controls can be painted in the same way that shapes can. As you have seen, you can make many visual enhancements to your programs either in the XAML code or in the C# code-behind. For example, to make a Button with a red background, you can use any of the following techniques:

+   >> Using XAML, choose a predefined solid color brush by name. For example:
+   <Button Background="Red">Click here</Button>

+   >> Using XAML, choose a color by specifying the amounts of red, green, and blue to combine into a single solid color. For example:
+   <Button Background="#FFFFFF0000">Click here</Button>

+   >> In XAML, use property tag syntax to describe a SolidColorBrush using a predefined color name. For example:
+   <Button>
+   <Button.Background>
+   <SolidColorBrush Color="Red" />
+   </Button.Background>Click here
+   </Button>