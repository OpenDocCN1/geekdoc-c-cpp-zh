terminology has changed. Table views use sections and rows; collection views use sections and items. The NSIndexPath class was updated in iOS 6 as well to reflect this scheme.

Collection views introduce a new kind of content called “decoration” views, which provide visual enhancements like backdrops. This class understands that cells and scrolling are just the starting point. You can customize the entire look to create coherent presentations using any metaphor you can imagine. Collection views also rethink headers and footers, transforming them into supplementary views with a little more API flexibility than those found in tables.

| Item | Collection Views | Tables |
| :--- | :--- | :--- |
| Primary class | `UICollectionView` | `UITableView` |
| Controller | `UICollectionViewController` | `UITableViewController` |
| Contents | Cells, supplementary views (for example, headers and footers), decoration views (backdrops and visual adornments) | Cells, headers, and footers |
| User-directed reloading | Flow updates in real time to match current data. Refresh controls in limited situations. | Refresh controls (`UIRefreshControl`) |
| Programmatic reloading | `reloadData` | `reloadData` |
| Reusable cells | `UICollectionViewCell` (`dequeueReusableCellWithReuseIdentifier:forIndexPath:`) | `UITableViewCell` (`dequeueReusableCellWithIdentifier:forIndexPath:`) |
| Registration | Register class or XIB for cell, supplementary, or decoration view reuse | Register class or XIB for cell reuse |
| Headers and footers | `UICollectionReusableView` | `UITableViewHeaderFooterView` |
| Layout | `UICollectionViewLayout` and `UICollectionViewFlowLayout` | Not applicable |
| Data source | `UICollectionViewDataSource` | `UITableViewDataSource` |
| Delegation | `UICollectionViewDelegate` | `UITableViewDelegate` |
| Layout delegation | `UICollectionViewDelegateFlowLayout` | Not applicable |
| Indexing | Sections and items | Sections and rows |
| Scrolling directions | Horizontal or vertical | Vertical |
| Visual effects | Set up via custom layouts | Not applicable |