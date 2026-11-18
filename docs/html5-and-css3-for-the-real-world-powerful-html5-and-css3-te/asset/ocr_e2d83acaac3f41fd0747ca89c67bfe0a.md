![](bbox=[0.27, 0.07, 0.69, 0.42])

Figure 9.5. Our left-most content area has articles split over three columns

# ## The column-width Property

The column-width property is like having a min-width for your columns. The browser will include as many columns of at least the given width as it can to fill up the element, up to the value of the column-count property. If the columns need to be wider to fill up all the available space, they will be.

```
```css
.parent {
  width: 400px;
  column-count: 3;
  column-width: 150px;
  column-gap: 10px;
}
```
```

For example, if we have a parent that is 400 pixels wide, a 10-pixel column gap, and the column-width is declared as 150px, the browser can fit two columns:

```
(400px width – 10px column gap) ÷ 150px width = 2.6
```

The browser rounds down to two columns, making columns that are as large as possible in the allotted space; in this case, that’s 195px for each column—the total