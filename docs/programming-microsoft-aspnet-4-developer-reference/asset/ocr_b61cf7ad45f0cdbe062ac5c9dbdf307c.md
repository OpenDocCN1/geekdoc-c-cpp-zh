Note that most of the time, though, you'll use selectors that match just a single DOM element. If multiple elements are selected, no data duplication will ever occur—only the reference is duplicated, not the data.

The jQuery cache is implemented as a plain dictionary where each element is characterized by name and a value. What about naming conventions to ensure uniqueness of entries? Binding data to DOM elements, in full respect of the jQuery philosophy, is also helpful because it makes it significantly simpler to name elements. Cached entries can have the same name as long as they are bound to different DOM elements.

# Working with Data in the In-Memory Cache

To add data to the cache, you select the DOM elements and then invoke the data function, passing the key and value.

```
$("#Grid1").data("DataSource", value)
```

The cache is fairly useful for storing data you download once and reuse frequently within the page. When you have a master/detail view and you get data for the detail view via Ajax, a call to the data function can save you roundtrips within the same session. Have a look at Figure 21-4.

![](bbox=[0.158, 0.486, 0.842, 0.908])

FIGURE 21-4 An Ajax page that retrieves customer details from the server.