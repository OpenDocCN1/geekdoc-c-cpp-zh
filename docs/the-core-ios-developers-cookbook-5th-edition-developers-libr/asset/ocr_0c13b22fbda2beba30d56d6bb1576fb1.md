Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/
iOS-7-Cookbook and go to the folder for Chapter 10.

# Recipe: Scrolling Horizontal Lists

Collection views offer the ability to create horizontal scrolling lists, a counterpart to table views that only scroll vertically. To accomplish this, you need to take a few things into account, primarily that flow layouts in their default state naturally wrap their sections. Consider Figure 10-5. It shows two collection views, both of which scroll horizontally. The top image consists of a single section with 100 items; the bottom has 100 sections of a single item each.

![](bbox=[0.25, 0.35, 0.76, 0.86])

Figure 10.5 Top: A single section with 100 items. Bottom: 100 sections with a single item each.