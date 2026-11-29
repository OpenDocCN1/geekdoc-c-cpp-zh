```
UICollectionViewFlowLayout *layout = [
    [UICollectionViewFlowLayout alloc] init];
layout.scrollDirection = UICollectionViewScrollDirectionHorizontal;

collectionView = [[UICollectionView alloc] initWithFrame:CGRectZero
    collectionViewLayout:layout];
collectionView.dataSource = self;
collectionView.delegate = self;
```

# Data Sources and Delegates

View controllers coordinating collection views declare UICollectionViewDataSource and UICollectionViewDelegate. Unlike with table views, when using a flow layout, a third protocol is also declared, UICollectionViewDelegateFlowLayout.

The delegate flow layout protocol coordinates layout information with your collection's layout instance through a series of callbacks. Your collection view's delegate adopts this protocol—that is, you do not have to specify a third collection view property like delegateFlowLayout.

As with table views, the data source provides section and item information and returns cells and other collection view items on demand. The delegate handles user interactions and provides meaningful responses to user changes. The flow layout delegate introduces section-by-section layout details and is, for the most part, completely optional. You'll read about flow layouts and their delegate callbacks in the next section.

# Flow Layouts

Flow layouts provided by the UICollectionViewFlowLayout class create organized grid presentations in an application. They provide built-in properties that you edit directly or establish via delegate callbacks. These properties specify how the flow sets itself up to place items onscreen. In its most basic form, the layout properties provide you with a geometric vocabulary, where you talk about row spacing, indentation, and item-to-item margins.

# Scroll Direction

The scrollDirection property controls whether sections are lined up horizontally (UICollectionViewScrollDirectionHorizontal) or vertically (UICollectionViewScrollDirectionVertical). Figure 10-1 demonstrates otherwise identical layouts with horizontal (left) and vertical (right) flows. The members of each grouped section wrap to available space, based on the current flow. Because there is more vertical space than horizontal space in the iPhone portrait presentation, section groups are longer and thinner in the horizontal flow than in the vertical flow.