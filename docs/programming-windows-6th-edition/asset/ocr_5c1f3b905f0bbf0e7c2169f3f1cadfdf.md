```
<Grid Margin="12 18 0 0"
   IsHitTestVisible="False" />
</UserControl>
```

The Polygon is similar to Polyline except that it automatically closes the figure and then fills the figure with the brush referenced by the Fill property.

The Thumb is DragStarted and DragDelta event handlers installed. The two elements that sit on top of the Thumb—the Border and TextBlock—visibly hide the Thumb but have their IsHitTestVisible properties set to false so that they don't block touch input from reaching the Thumb.

The BorderBrush property of the Border has a binding to the Foreground property of the root element. Foreground, you'll recall, is defined by the Control class and inherited by UserControl and propagated through the visual tree. The Foreground property of the TextBlock automatically gets this same brush. The Text property of the TextBlock element is bound to the Text property of the control. UserControl doesn't have a Text property, which strongly suggests that Text defines it.

The code-behind file confirms that supposition. Much of this class is devoted to defining a Text property backed by a dependency property:

```
Project AlphabetBlocks | File: Block.xaml.cs
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls.Primitives;

namespace AlphabetBlocks
{
    public sealed partial class Block : UserControl
    {
        static int zindex;

        static Block()
        {
            TextProperty = DependencyProperty.Register("Text",
                typeof(string),
                typeof(Block),
                new PropertyMetadata("?"));
        }

        public static DependencyProperty TextProperty { private set; get; }

        public static int ZIndex
        {
            get { return ++zindex; }
        }

        public Block()
        {
            this.InitializeComponent();
        }
    }
```