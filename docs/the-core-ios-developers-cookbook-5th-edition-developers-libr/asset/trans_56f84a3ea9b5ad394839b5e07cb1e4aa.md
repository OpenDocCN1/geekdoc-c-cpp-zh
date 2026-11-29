

![](img/7fb1770b24e24978c260ab0c4aeba5d4_435_0.png)

图 10-1 水平（左）和垂直（右）流向决定了集合视图的整体滚动方向。左图是左右滚动，右图是上下滚动。在每个示例中，流式布局自动处理每一行末尾的换行职责。左图每行有 6 个项目，右图每行有 4 个项目。每个分区包含 12 个项目。

## 项目大小与行间距

使用 `itemSize` 属性来指定每个屏幕项目的默认大小，就像图 10-1 中的小方块那样。`minimumLineSpacing` 和 `minimumInteritemSpacing` 属性指定在分区内对象之间需要预留多少空间。行间距始终位于流向方向上每一行之间。例如，行间距指的是图 10-1（左）中 S0(0) 和 S0(6) 之间的空间，或者是图 10-1（右）中 S0(0) 和 S0(4) 之间的空间。项目间距与行方向垂直（成直角），指定连续项目之间要留出的间隙，例如 S0(0) 和 S0(1) 之间以及 S0(1) 和 S0(2) 之间的间隙。

图 10-2 展示了这些属性的实际效果，在此例中使用了垂直流向。左图显示了一致的 10 点间距。中图将行间距扩展到 50 点。此空间出现在项目行之间，即流向从一行换到下一行的地方。右图将项目间距扩展到 30 点。项目间距出现在每一行中，在每个对象之间添加间隔符。

与 iOS 6 及更高版本中引入的许多新布局项目一样，这些设置是请求值。具体来说，间距可能会超过你指定的任何数值，但布局会尝试尊重你分配的最低值。

你可以直接设置上述布局属性以分配应用于整个集合的默认值。你还可以使用流式布局代理回调方法从代码中指定数值。在运行时设置这些值比默认设置提供了更细腻的粒度，因为它们是逐分区、逐项目地应用，而不是全局应用。以下方法处理项目大小和最小间距：

- `collectionViewLayout:sizeForItemAtIndexPath:`—对应 `itemSize` 属性，基于逐项目基础。
- `collectionViewLayout:minimumLineSpacingForSectionAtIndex:`—对应 `minimumLineSpacing` 属性，但基于逐分区基础进行控制。
- `collectionViewLayout:minimumInteritemSpacingForSectionAtIndex:`—对应 `minimumInteritemSpacing` 属性，同样基于逐分区基础。

在这些方法中，第一项大小提供的方法是 iOS 开发中最常用于适应性的。它允许你构建项目大小不一的集合，而不同于图 10-2 中显示的那些。本章稍后展示的第 10-4 节图展示了一个能根据多尺寸内容自动调整自身的流式布局。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_436_0.png)

图 10-2 最小行间距和项间距控制项目中在每个分区内如何换行。项目大小指定每个单元格的尺寸。左图使用默认间距。中图将行间距增加到 50 点。右图将项间距增加到 30 点。

## 头部和底部大小

`headerReferenceSize` 和 `footerReferenceSize` 属性定义头部和底部项目应该有多宽或多高。注意图 10-3 中上方两张和下方两张截图中这些项目的范围差异。顶部的水平流为这两个项目使用 60 点宽的间距。底部的垂直流使用 30 点高的间距。虽然你为这些属性提供了完整的 CGSize，但布局在任意时刻只使用其中一个字段，基于流向。对于水平流，是宽度字段；对于垂直流，是高度。

以下是生成图 10-3 布局所使用的两个回调。尽管任意时刻只使用一个字段，它们仍返回完整的尺寸结构。如果代理未实现这些方法，流式布局对象将使用上述属性值：

```
- (CGSize) collectionView:(UICollectionView *)collectionView
    layout:(UICollectionViewLayout *)collectionViewLayout
referenceSizeForHeaderInSection:(NSInteger)section
{
    return CGSizeMake(60.0f, 30.0f);
}
```

```
- (CGSize) collectionView:(UICollectionView *)collectionView
    layout:(UICollectionViewLayout *)collectionViewLayout
referenceSizeForFooterInSection:(NSInteger)section
{
    return CGSizeMake(60.0f, 30.0f);
}
```

## 内边距

两个最小间距属性定义了分区内每个项目与其他项目的关系。相比之下，`sectionInset` 属性描述了分区的边缘如何添加填充。此填充影响分区与其可选头部和底部的关系，以及分区之间如何相互分开。

边缘内边距由一组（上、左、下、右）值组成。图 10-3 展示了这在集合视图中是如何工作的。图 10-3 中的每个截图都展示了一个使用相同边缘内边距的流：顶部 50 点，底部 30 点，左右各 10 点：

```
UIEdgeInsetsMake(50.0f, 10.0f, 30.0f, 10.0f)
```

顶部屏幕显示水平流，底部屏幕显示垂直流。在每种情况下，你都能看到内边距如何影响布局。内边距将内容项目与其封闭容器隔开。在水平流中，内容项目在垂直方向上从集合视图顶部进行调整以留出顶部空间，并在水平方向上从头部和底部进行调整。在垂直流中，内容项目的填充发生在头部下方和底部上方。同样，左右间距也被整合在集合视图边缘与包含的项目之间。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_438_0.png)

![](img/7fb1770b24e24978c260ab0c4aeba5d4_438_1.png)

![](img/7fb1770b24e24978c260ab0c4aeba5d4_438_2.png)

![](img/7fb1770b24e24978c260ab0c4aeba5d4_438_3.png)

图 10-3 分区内边距控制通向分区项目及其外的空间。顶部图像显示水平流，底部图像显示垂直流。所有图像均使用顶部 50 点间距和底部 30 点间距，以及左右各 10 点间距。

## 配方：基础集合视图流

配方 10-1 介绍了一个基础集合视图控制器实现，支持可选的头部和底部。此配方实现了你需要用于简单基于网格的流式布局的必需数据源和代理方法。Apple 提供了许多属性来配置常见集合视图和流式布局代理方法的响应。使用这些提供的属性并对源进行简单修改，可以调整要查看的分区数、每分区的项目数以及控制整体流的其他布局细节。

布尔属性决定集合视图是否使用头部和底部。可以通过实现配方 10-1 中的前两个引用尺寸请求来配置大小。你会在 `Flow Layout` pragma mark 之后找到这两个方法，一个用于头部，一个用于底部。向头部或底部流代理方法返回 0 尺寸会告诉集合视图省略相关分区的这些功能。当你返回任何其他尺寸时，集合视图将继续请求头部或底部的辅助视图。

在使用数据源之前，请务必注册所有单元格和辅助视图类。配方 10-1 在其 `viewDidLoad` 方法中注册其类。一旦注册，你可以按需出队实例。你无需检查出队请求是否返回可用实例。这些方法会在需要时为你创建并初始化实例。

我们鼓励你深入查看配方 10-1 的示例代码，调整每个布局值和回调（这正是为了创建你在本节中已看到的图表所做的），以观察它们如何影响整体流和外观。配方 10-1 为测试集合视图并查看每个属性如何影响最终呈现提供了一个绝佳的起点。

### 配方 10-1 带流式布局的基础集合视图控制器

```
@interface TestBedViewController : UICollectionViewController
// 布局和集合视图配置
@property (nonatomic, assign) BOOL useHeaders;
@property (nonatomic, assign) BOOL useFooters;
@property (nonatomic, assign) NSInteger numberOfSections;
@property (nonatomic, assign) NSInteger itemInSection;
@end

@implementation TestBedViewController

#pragma mark Flow Layout
- (CGSize)collectionView:(UICollectionView *)collectionView
layout:(UICollectionViewLayout *)collectionViewLayout
referenceSizeForHeaderInSection:(NSInteger)section
{
    return self.useHeaders ? CGSizeMake(60.0f, 30.0f) : CGSizeZero;
}
```

