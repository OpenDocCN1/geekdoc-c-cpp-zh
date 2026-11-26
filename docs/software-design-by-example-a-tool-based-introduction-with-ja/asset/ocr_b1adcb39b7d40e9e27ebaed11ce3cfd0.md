![](bbox=[0.15, 0.06, 0.85, 0.21])

# ## 11.2 How can we position rows and columns?

Now that we know how big each cell is we can figure out where to put it. Suppose we start with the upper left corner of the browser: upper because we lay out the page top-to-bottom and left because we are doing left-to-right layout. If the cell is a block, we place it there. If the cell is a row, on the other hand, we get its height and then calculate its lower edge as y1 = y0 + height. We then place the first child’s lower-left corner at (x0, y1), the second child’s at (x0 + width0, y1), and so on (Figure 11.3). Similarly, if the cell is a column we place the first child at (x0, y0), the next at (x0, y0 + height0), and so on.

To save ourselves some testing we will derive classes that know how to do layout from the classes we wrote before. Our blocks are:

```
export class PlacedBlock extends Block {
  constructor (width, height) {
    super(width, height)
    this.x0 = null
    this.y0 = null
  }

  place (x0, y0) {
    this.x0 = x0
    this.y0 = y0
  }

  report () {
    return {
      'block', this.x0, this.y0,
      this.x0 + this.width,
      this.y0 + this.height
    }
  }
}
```

while our columns are:

```
export class PlacedCol extends Col {
  constructor (...children) {
    super(...children)
    this.x0 = null
    this.y0 = null
  }

  place (x0, y0) {
    this.x0 = x0
    this.y0 = y0
```