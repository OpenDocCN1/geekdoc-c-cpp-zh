```
Return RedirectToAction("Index")
End If
Return View(product)
End Using
End Function
```

# Areas

An area is a self-contained part of an MVC application that manages its own models, controllers, and views. You can even define routes specific to an area. To create a new area, select Add . Area from the project context menu in the Solution Explorer. The Add Area dialog, as in Figure 17-7, prompts you to provide a name for your area.

![](bbox=[0.14, 0.35, 0.86, 0.46])

# FIGURE 17-7

After you click Add, many new files are added to your project to support the area. Figure 17-8 shows a project with an area added to it named Shop.