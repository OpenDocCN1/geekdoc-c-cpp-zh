```
},
    new ScrollPane(directionsArea)
      -> BorderPanel.Position.Center)
  }

  listenTo(recipeList.selection, ingredientsList.selection, directionsArea,
    ingredientNameField, amountField)
  reactions += {
    case e:SourceChanged =>
      if(e.source==recipeList) {
        if(recipeList.selection.items.isEmpty) {
          setFields(recipeList.selection.leadIndex)
        }
      } else if(e.source==ingredientList) {
        if(recipeList.selection.items.isEmpty &&
          !ingredientList.selection.items.isEmpty) {
          val rIndex = recipeList.selection.leadIndex
          val iIndex = ingredientList.selection.leadIndex
          setIngredients(recipes(rIndex).ingredients(index))
        }
      }

    case e:FocusLost =>
      val rIndex = recipeList.selection.leadIndex
      if(e.source==directionsArea) {
        recipes(rIndex) = recipes(rIndex).copy(directions=directionsArea.text)
      } else if(e.source==ingredientNameField) {
        if(recipeList.selection.items.isEmpty &&
          !ingredientList.selection.items.isEmpty) {
          val rIndex = recipeList.selection.leadIndex
          val iIndex = ingredientList.selection.leadIndex
          changeIngredientName(rIndex,iIndex)
        }
      } else if(e.source==amountField) {
        if(recipeList.selection.items.isEmpty &&
          !ingredientList.selection.items.isEmpty) {
          val rIndex = recipeList.selection.leadIndex
          val iIndex = ingredientList.selection.leadIndex
          changeAmount(rIndex,iIndex)
        }
      }
  }

  menuBar = new MenuBar {
    contents += new Menu("File") {
      contents += new MenuItem(Action("Open")(openFile))
      contents += new MenuItem(Action("Save")(saveFile))
      contents += new Separator
      contents += new MenuItem(Action("Exit")(sys.exit(0)))
    }
    contents += new Menu("Recipe") {
      contents += new MenuItem(Action("Add")(addRecipe))
      contents += new MenuItem(Action("Remove")(removeRecipe))
    }
  }

  size = new Dimension(800,600)
}
```