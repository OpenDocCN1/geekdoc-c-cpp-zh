

```scala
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
  val name = Dialog.showInput(recipeList, "What is the name of this recipe?",
    "Input", Dialog.Message.Question, Nil, "")
  name match {
    case Some(n) =>
      recipes = recipes :+ Recipe(name, get)
      List(Ingredient("Ingredient","amount")),"Directions")
      recipeList.listData = recipes.map(_.name)
      recipeList.selectIndices(recipes.length-1)
      setFields(recipes.last)
    case None =>
  }
}

def removeRecipe {
  if(!recipeList.selection.items.isEmpty) {
    recipes = recipes.patch(recipeList.selection.leadIndex,List(),1)
    if(recipes.isEmpty) {
      recipes = Array(Recipe("New recipe",
        List(Ingredient("Ingredient","amount")),"Directions"))
    }
    recipeList.listData = recipes.map(_.name)
    recipeList.selectIndices(0)
    setFields(recipes.head)
  }
}

def changeIngredientName(r:Int, i:Int) {
  val ing = recipes(r).ingredients(i)
  recipes(r) = recipes(r).copy(ingredients = {
    recipes(r).ingredients.patch(i,List(Ingredient(
      ingredientNameField.text,ing.amount)),1)
  })
  ingredientList.listData = recipes(r).ingredients.map(_.name)
  ingredientList.selectIndices(i)
}

def changeAmount(r:Int, i:Int) {
  val ing = recipes(r).ingredients(i)
  recipes(r) = recipes(r).copy(ingredients = {
    recipes(r).ingredients.patch(i,List(Ingredient(
      ing.name,amountField.text)),1)
  })
}

val frame = new MainFrame {
  title = "Recipe Book"
  contents = new BorderPanel {
    layout += (new ScrollPane(recipeList)
      -> BorderPanel.Position.West)
    layout += (new SplitPane(Orientation.Horizontal,
      new BorderPanel {
        layout += (ingredientListPanel
          -> BorderPanel.Position.West)
        layout += (ingredientDataPane
          -> BorderPanel.Position.Center)
      }),
    new ScrollPane(directionsArea)
      -> BorderPanel.Position.Center)
  }

  listenTo(recipeList.selection, ingredientList.selection, directionsArea,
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
          setIngredients(recipes(rIndex).ingredients(iIndex))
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

frame.visible = true
```

花些时间通读这段代码，确保你理解其中的所有部分。本节中代码的呈现方式反映了你可能编写它的方式。编写代码是一个非常非线性的过程。你不能指望从头到尾直接写完一个程序。你通常会在代码的不同部分之间跳转，处理需要完成的区域。这段代码大量使用函数来分解任务。在你自己的代码中这样做将有助于保持条理，并使其更易于理解。

这段代码有多个方面不够理想。有几种方法可以使 GUI 进入不一致的状态。在文件读取方面，它也不够健壮，如果你随意操作，可能会导致它崩溃。发现这些不足并修复它们，留给学生作为练习。

## 11.7 本章结束材料

### 11.7.1 概念总结

- 当今人们交互的大多数程序都具有图形用户界面（GUI）。
- 我们可以使用 `scala.swing` 包中的类型在 Scala 中编写 GUI。该包封装了 `javax.swing` 包中的代码，而后者又建立在 `java.awt` 包之上。偶尔我们需要回到 Java 库以包含某些类型的功能。
- GUI 的元素称为组件。`scala.swing` 库中有许多不同的主动组件和被动组件。你应该查阅 API 以查看所有可用内容。
  - 要表示窗口，可以使用 `Frame`、`Dialog` 或 `MainFrame`。
  - 有许多不同的主动组件，从简单的 `Button` 到复杂的 `Table`。
  - 复杂的 GUI 是使用面板和窗格组件构建的。这些组件可以容纳其他组件，包括其他面板和窗格。不同的面板和窗格对其内容的放置和大小有不同的规则。
  - 窗口类型可以是一个持有菜单的 `MenuBar`。这些可以持有多种类型，包括 `MenuItem` 和其他菜单。
  - 你可以通过将 `tooltip` 成员设置为适当的 `String` 值，在用户将鼠标悬停在组件上时显示其他信息。
- GUI 的用户交互与终端应用程序不同，后者有一个输入点，并在等待信息时可能会阻塞。
  - `scala.swing` 中的模型使用发布者和反应器。任何可能接收输入并需要通知其他代码的组件都将是一个 `Publisher`。可以指示组件 `listenTo` 或 `deafTo` 各种发布者。然后需要设置适当的 `reactions` 来处理它们正在监听的内容。

