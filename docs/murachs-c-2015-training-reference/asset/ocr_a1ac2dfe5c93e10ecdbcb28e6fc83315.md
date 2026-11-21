# # How to use the Entity Data Model Designer

After you create an Entity Data Model for an application, you can access and edit it in the Entity Data Model Designer. The topics that follow show you how.

# ## Basic skills for using the designer

Figure 24-5 describes some basic skills for using the Entity Data Model Designer. This designer is displayed automatically when you first create the model. If you need to redisplay it later, just double-click on the edmx file in the Solution Explorer. The first entity in the model will be selected automatically, and the properties of that entity will be shown in the Properties window.

You can also use the Model Browser and Mapping Details windows in conjunction with the Entity Data Model Designer. If these windows aren’t displayed when you display the Entity Designer, you can right-click on the design surface and choose the window from the shortcut menu that appears. Then, these windows will be displayed as shown in this figure. You’ll learn how to use the Model Browser and the Mapping Details window in the next two figures.

The Entity Framework Toolbox is also available when the Entity Designer is displayed. You can look back to figure 24-4 to see the components that are available from this toolbox. Although you can use these components to create new entities and associations and to implement inheritance, you may find it easier to do that by right-clicking on the designer and using the dialog boxes that are available from the shortcut menus.

In general, the skills for using the designer are straightforward, so you can use normal Visual Studio techniques to work with it. But note that if you change the Name property of an entity, Visual Studio automatically changes the Entity Set Name property so it’s the same as the Name property appended with the letter “s”.