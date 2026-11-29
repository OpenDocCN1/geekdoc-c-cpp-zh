![](bbox=[0.11, 0.1, 0.39, 0.44])

Figure 15.6 List of referenced components in this project.

Nothing will seem to change in the project. To verify that the component has been added, open Project, Properties, and bring up the References tab, where you should see the component among the others available to your project. See Figure 15.6.

# ## Testing LuaInterface

Here is our first short example program that loads a Lua script file. The form for this program has a TextBox control, which is used as a simple console for printing out text from both the Lua script and our Basic code. Figure 15.7 shows the result of the program.

```
```csharp
public partial class Form1 : Form
{
    private TextBox textBox1;
    public Lua lua;

    public Form1()
    {
```
```