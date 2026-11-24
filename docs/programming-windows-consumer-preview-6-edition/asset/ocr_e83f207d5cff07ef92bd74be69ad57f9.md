+   FrameworkElement
+   UIElement
+   Visual
+   DependencyObject
+   DispatcherObject
+   ContentElement
+   FrameworkContentElement
+   TextElement
+   TextBlock
+   Run
+   InlineUIContainer
+   BlockUIContainer
+   Paragraph
+   List
+   ListItem
+   Section
+   Table
+   TableRowGroup
+   TableRow
+   TableCell
+   Column
+   ColumnDefinition
+   RowDefinition
+   Grid
+   StackPanel
+   DockPanel
+   WrapPanel
+   Canvas
+   Panel
+   Decorator
+   Border
+   AdornerDecorator
+   Viewbox
+   ScrollViewer
+   ScrollContentPresenter
+   ItemsPresenter
+   HeaderedContentControl
+   ContentControl
+   UserControl
+   Page
+   Frame
+   Window
+   NavigationWindow
+   Application
+   ResourceDictionary
+   Style
+   Template
+   ControlTemplate
+   DataTemplate
+   ItemsPanelTemplate
+   HierarchicalDataTemplate
+   Trigger
+   EventTrigger
+   DataTrigger
+   MultiTrigger
+   MultiDataTrigger
+   Storyboard
+   AnimationTimeline
+   DoubleAnimation
+   ColorAnimation
+   PointAnimation
+   ObjectAnimationUsingKeyFrames
+   DoubleAnimationUsingKeyFrames
+   ColorAnimationUsingKeyFrames
+   PointAnimationUsingKeyFrames
+   KeySpline
+   KeyTime
+   DiscreteDoubleKeyFrame
+   LinearDoubleKeyFrame
+   SplineDoubleKeyFrame
+   DiscreteColorKeyFrame
+   LinearColorKeyFrame
+   SplineColorKeyFrame
+   DiscretePointKeyFrame
+   LinearPointKeyFrame
+   SplinePointKeyFrame
+   DiscreteObjectKeyFrame
+   LinearObjectKeyFrame
+   SplineObjectKeyFrame
+   EasingFunctionBase
+   CircleEase
+   BackEase
+   BounceEase
+   CubicEase
+   ElasticEase
+   ExponentialEase
+   PowerEase
+   QuadraticEase
+   QuarticEase
+   QuinticEase
+   SineEase
+   Timeline
+   Clock
+   ClockGroup
+   AnimationClock
+   Storyboard
+   BeginStoryboard
+   PauseStoryboard
+   ResumeStoryboard
+   SkipStoryboardToFill
+   SetStoryboardSpeedRatio
+   RemoveStoryboard
+   EventTrigger
+   Trigger
+   MultiTrigger
+   DataTrigger
+   MultiDataTrigger
+   PropertyTrigger
+   DataTrigger
+   MultiDataTrigger
+   Binding
+   MultiBinding
+   PriorityBinding
+   RelativeSource
+   StaticResource
+   DynamicResource
+   TemplateBinding
+   BindingBase
+   BindingExpression
+   MultiBindingExpression
+   PriorityBindingExpression
+   ValueConverter
+   IValueConverter
+   IMultiValueConverter
+   ValidationRule
+   ExceptionValidationRule
+   DataErrorValidationRule
+   NotifyDataErrorInfo
+   IDataErrorInfo
+   INotifyDataErrorInfo
+   IEditableObject
+   IEditableCollectionView
+   IEditableCollectionViewAddNewItem
+   IEditableCollectionViewCancelNewItem
+   IEditableCollectionViewEditItem
+   IEditableCollectionViewRemoveItem
+   IEditableCollectionViewTransaction
+   ICollectionView
+   ICollectionViewFactory
+   ICollectionViewLiveShaping
+   IItemProperties
+   IItemProperty
+   IComparer
+   IEqualityComparer
+   INotifyCollectionChanged
+   INotifyPropertyChanged
+   PropertyChangedEventHandler
+   PropertyChangedEventArgs
+   CollectionChangedEventHandler
+   NotifyCollectionChangedEventArgs
+   NotifyCollectionChangedAction
+   ObservableCollection
+   ReadOnlyObservableCollection
+   BindingList
+   ListCollectionView
+   CollectionViewSource
+   DataView
+   DataTable
+   DataSet
+   DataRow
+   DataColumn
+   DataRelation
+   DataViewManager
+   DataTableReader
+   DataRowView
+   DataRowCollection
+   DataColumnCollection
+   DataRelationCollection

# Layout Weirdness or Normalcy?

Suppose you have a StackPanel and you decide that one of the items in this StackPanel should be a ScrollViewer with another StackPanel. To determine what might happen in such a situation, you might experiment with the StackPanelWithScrolling project and change the XAML file like so:

```
```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <StackPanel>
        <ScrollViewer>
            <StackPanel Name="stackPanel" />
        </ScrollViewer>
    </StackPanel>
</Grid>
```
```

When you try it out, you'll discover it doesn't work. You can't scroll. What happened?

Becoming acquainted with the mechanics of layout is an important part of being a crafty Windows Runtime developer, and the best way to make this acquaintance is to write your own Panel derivatives. That job awaits us in a future chapter.

The conflict here results from the different ways in which StackPanel and ScrollViewer calculate their desired heights. The StackPanel calculates a desired height based on the total height of all its children. In the vertical dimension (by default), StackPanel is entirely child-driven. To calculate a total height, it offers to each of its children an infinite height. (When you write your own Panel derivatives, you'll see that I'm not speaking metaphorically or abstractly. A Double.PositiveInfinity value actually comes into play!) The children respond by calculating a desired height based on their natural size. The StackPanel adds these heights to calculate its own desired height.