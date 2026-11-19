```
layout += (new GridPanel(2,1) {
  contents += new Label("Name")
  contents += new Label("Amount")
} -> BorderPanel.Position.West
layout += (new GridPanel(2,1) {
  contents += ingredientNameField
  contents += amountField
} -> BorderPanel.Position.Center)
}

def openFile {
  val chooser = new FileChooser
  if(chooser.showOpenDialog(recipeList)==FileChooser.Result.Approve) {
    val src = Source.fromFile(chooser.selectedFile)
    val lines = src.getLines
    recipes = Array.fill(lines.next.toInt)(Recipe(
      lines.next,
      List.fill(lines.next.toInt)(Ingredient(lines.next,lines.next)),
      {
        var dir = ""
        var line = lines.next
        while(line!=".") {
          dir += (if(dir.isEmpty) "" else "\\n")+line
          line = lines.next
        }
        dir
      }
    ))
    src.close()
    recipeList.listData = recipes.map(_.name)
    recipeList.selectIndices(0)
    setFields(recipes(0))
  }
}

def saveFile {
  val chooser = new FileChooser
  if(chooser.showSaveDialog(recipeList)==FileChooser.Result.Approve) {
    val pw = new PrintWriter(chooser.selectedFile)
    pw.println(recipes.length)
    for(r <- recipes) {
      pw.println(r.name)
      pw.println(r.ingredients.length)
      for(ing <- r.ingredients) {
        pw.println(ing.name)
        pw.println(ing.amount)
      }
      pw.println(r.directions)
      pw.println(".")
    }
    pw.close()
  }
}

def addRecipe {
```