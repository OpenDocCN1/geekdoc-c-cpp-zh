Now, suppose that in the idea of refactoring, you want to change the code a bit so that the color and the door variables are encapsulated in public .NET properties. The refactoring capabilities of Visual Studio 2010 allow you to simply right-click either of these properties in the document window and select Refactor ➤ Encapsulate Field. This will pull up the Encapsulate Field dialog shown in Figure 16-28.

![](bbox=[0.08, 0.17, 0.65, 0.46])

# FIGURE 16-28

From this dialog, you can provide the name of the property and click the OK button. This will turn the selected public field into a private field, while also encapsulating the field in a public .NET property. After you click OK, the code will be reworked into the following (after redoing both fields):

```
namespace ConsoleApplication1
{
    public class Car
    {
        private string _color;
        public string Color
        {
            get { return _color; }
            set { _color = value; }
        }
        private string _doors;
        public string Doors
        {
            get { return _doors; }
            set { _doors = value; }
        }
        public int Go()
        {
            int speedMph = 100;
            return speedMph;
        }
    }
}
```