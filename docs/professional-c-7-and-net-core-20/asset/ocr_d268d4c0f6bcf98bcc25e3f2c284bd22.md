# CONTROLS

Because of the many controls available for Windows Apps, it’s good to know about the hierarchy of controls and UI classes some specific base classes. Knowing these makes it easier to work with the UWP controls, where we also know what you can do with these types.

Let’s get into the hierarchy of the UI classes with Windows Apps.

+   DependencyObject—This class is on top of the hierarchy for the Windows Runtime XAML elements. Every class that derives from DependencyObject can have dependency properties. You’ve already seen dependency properties with the introduction to XAML in this chapter.

+   UIElement—This is the base class for elements with visual appearance. This class offers functionality for user interaction, such as pointer events (PointerPressed, PointerMoved, and so on), key handling events (KeyDown, KeyUp), focus events (GotFocus, LostFocus), pointer captures (CapturePointer, PointerCanceled, and so on), drag and drop (DragOver, Drop, and so on). This class also offers the new Lights property that’s been available since build 15063 for highlighting via light.

+   FrameworkElement—The class FrameworkElement derives from UIElement and adds more features. Classes deriving from FrameworkElement can participate in the layout system. The properties MinWidth, MinHeight, Height, and Width are defined by the FrameworkElement class. Lifetime events are defined by FrameworkElement as well: Loaded, SizeChanged, Unloaded, are some of these events. Data binding features are another group of functionalities defined by the FrameworkElement class. This class defines the DataContext, DataContextChanged, SetBinding, and GetBindingExpression APIs.

+   Control—The class Control derives from FrameworkElement, and is the base class for UI controls—for example, TextBox, Button, DatePicker, SearchBox, UserControl, and others. Controls typically have a default style with a ControlTemplate that is assigned to the Template property. The Control class defines overridable On* methods for the events defined by the base class UIElement. Controls define template properties for the foreground, background, and the border (Foreground, Background, BorderBrush, BorderThickness), and properties to enable it and use keyboard tabs to access it (IsTabStop, TabIndex).

+   ContentControl—The class ContentControl derives from Control and enables you to have any content as child of the control. Examples of ContentControl are AppBar, Frame, ButtonBase, GroupItem, and ToolTip controls. The ContentControl defines the Content property where any content can be assigned, a ContentTemplate property to assign a DataTemplate, a ContentTemplateSelector to dynamically assign a data template, and the ContentTransitions property for simple animations.

+   ItemsControl—Contrary to the ContentControl, which can only have one content, the ItemsControl can view a content list. While the ContentControl defines the Content property to list its child items, the ItemsControl defines this with the Items property. Both ContentControl and ItemsControl derive from the base class Control. The Items control can display a fixed number of items or items that are bound through a list. Controls that derive from ItemsControl are ListView, GridView, ListBox, Pivot, and Selector.

+   Panel—Another class that can serve as a container of items is the Panel class. This class derives from the base class FrameworkElement. Panels are used to position and arrange child objects. Examples of classes that derive from Panel are Canvas, Grid, StackPanel, VariableSizedWrapGrid, VirtualizingPanel, ItemsStackPanel, ItemsWrapGrid, and RelativePanel. Panel controls are discussed later in the section “Layout Panels.”

+   RangeBase—This class derives from the Control class and is the base class for ProgressBar, ScrollBar, and Slider. RangeBase defines the Value property for the current value, Minimum and Maximum properties, and a ValueChanged event handler.

+   FlyoutBase—This class directly derives from DependencyObject and enables you to show user interfaces on top of other elements—in other words, they “fly out.”