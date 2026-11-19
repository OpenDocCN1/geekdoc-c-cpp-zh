

这里也有一个可能显得奇怪的元素。Scala 集合没有一个简单的 remove 方法来移除特定索引处的项目，而是拥有一个更灵活的 patch 方法。patch 方法可以从某个索引开始，用另一个集合替换集合的一部分。当用空集合调用时，它会在指定位置移除指定数量的元素。这段代码还会检查最后一个元素是否被移除，如果是，则添加一个默认元素。因此，食谱书永远不会为空。

编写这些后，GUI 现在可以响应我们的所有菜单选项。它缺少的是显示不同食谱信息或编辑该信息的能力。对于第一部分，我们需要监听 ListView 以了解选择何时发生变化。当选择发生变化时，我们也需要做出响应。由于已经编写了 setFields 函数，这部分的第二步就变得相当容易了。

```scala
listenTo(recipeList.selection)
reactions += {
  case e: SelectionChanged =>
    if (!recipeList.selection.items.isEmpty) {
      setFields(recipes(recipeList.selection.leadIndex))
    }
}
```

这段代码可以添加到 frame 的块中，以获得所需的行为。

剩下的就是拥有编辑食谱的能力。这需要响应与食材相关的面板可能发生的不同事件。这段代码可以放在多个不同的位置。有两种合理的方式。一种是将代码放在程序的单一位置，以便轻松找到所有不同的响应。第二种方法是将响应放在将这些元素添加到 GUI 的代码附近。第二种方法的优势是，与给定组件相关的一切都倾向于留在代码的某个部分。我们将在这里采用第二种风格。

添加和移除食材的按钮之前只是打印表示已被点击的行。需要将它们更改为调用执行我们想要操作的函数。所有编辑食谱内容的函数只有在 recipeList 中选中了食谱时才能工作。因此，首先要做的是检查是否选中了某项。如果没有选中任何内容，则不会执行任何操作，因为我们不知道要编辑哪个食谱。鉴于此，addIngredient 函数及其使用的辅助函数可以这样编写。

```scala
def setIngredients(ingr: Ingredient) {
  ingredientNameField.text = ingr.name
  amountField.text = ingr.amount
}
def addIngredient {
  if (!recipeList.selection.items.isEmpty) {
    val index = recipeList.selection.leadIndex
    val oldIngrs = recipes(index).ingredients
    val newIngr = Ingredient("Stuff", "Some")
    recipes(index) = recipes(index).copy(ingredients = oldIngrs :+ newIngr)
    ingredientList.listData = recipes(index).ingredients.map(_.name)
    ingredientList.selectIndices(recipes(index).ingredients.length - 1)
    setIngredients(recipes(index).ingredients.last)
  }
}
```

这段代码检查是否选中了某项，找到选择的索引，创建一个新的默认食材，然后制作一个修改后的食谱并调整 GUI。removeIngredient 函数类似，但它还需要检查是否从该 ListView 中选中了某个食材。

```scala
def removeIngredient {
  if (!recipeList.selection.items.isEmpty &&
    !ingredientList.selection.items.isEmpty) {
    val rIndex = recipeList.selection.leadIndex
    val iIndex = ingredientList.selection.leadIndex
    val shortIngr = recipes(rIndex).ingredients.patch(iIndex, List(), 1)
    recipes(rIndex) = recipes(rIndex).copy(ingredients = shortIngr)
    ingredientList.listData = recipes(rIndex).ingredients.map(_.name)
    ingredientList.selectIndices(0)
    setIngredients(recipes(rIndex).ingredients.head)
  }
}
```

如前所述，这段代码使用一些局部变量来存储频繁使用的值。它还利用 patch 方法从 List 中移除一个元素。剩下的就是让编辑 TextFields 或 TextArea 能够修改 recipes 数组中存储的数据，并且选择食材会改变显示的内容。最容易更改的字段是 directions，因为它是食谱本身的一个字段。要实现这一点，需要监听 directionsArea 发生的事情。当用户在 TextArea 或 TextField 中输入文本时，它会触发 ValueChanged 事件。然而，我们并不想为每个字符都更改内容。我们只需要知道他们何时编辑完成。对于文本元素，当用户将焦点移动到 GUI 的其他部分时，就完成了编辑。因此，我们将监听 FocusLost 事件。我们还需要开始监听不同的文本元素。以下是我们需要在 frame 中更改监听和响应代码的内容。

```scala
listenTo(recipeList.selection, ingredientList.selection,
  directionsArea, ingredientNameField, amountField)
reactions += {
  case e: SelectionChanged =>
    if (e.source == recipeList) {
      if (!recipeList.selection.items.isEmpty) {
        setFields(recipes(recipeList.selection.leadIndex))
      }
    } else if (e.source == ingredientList) {
      if (!recipeList.selection.items.isEmpty &&
        !ingredientList.selection.items.isEmpty) {
        val rIndex = recipeList.selection.leadIndex
        val iIndex = ingredientList.selection.leadIndex
        setIngredients(recipes(rIndex).ingredients(iIndex))
      }
    }
  case e: FocusLost =>
    val rIndex = recipeList.selection.leadIndex
    if (e.source == directionsArea) {
      recipes(rIndex) = recipes(rIndex).
        copy(directions = directionsArea.text)
    } else if (e.source == ingredientNameField) {
      if (!recipeList.selection.items.isEmpty &&
        !ingredientList.selection.items.isEmpty) {
        val rIndex = recipeList.selection.leadIndex
        val iIndex = ingredientList.selection.leadIndex
        changeIngredientName(rIndex, iIndex)
      }
    } else if (e.source == amountField) {
      if (!recipeList.selection.items.isEmpty &&
        !ingredientList.selection.items.isEmpty) {
        val rIndex = recipeList.selection.leadIndex
        val iIndex = ingredientList.selection.leadIndex
        changeAmount(rIndex, iIndex)
      }
    }
  }
}
```

这段代码适用于 directionsArea 和选择食材。它还为两个不同的 TextFields 设置了内容，因此我们只剩下编写两个函数。在 FocusLost 的情况下，代码会检查事件的来源。事件的来源是事件来自的组件。如果是 directionsArea，它会按这里所示的方式修改食谱。

食材的修改是通过这些函数完成的。

```scala
def changeIngredientName(r: Int, i: Int) {
  val ing = recipes(r).ingredients(i)
  recipes(r) = recipes(r).copy(ingredients = {
    recipes(r).ingredients.patch(i, List(Ingredient(
      ingredientNameField.text, ing.amount)), 1)
  })
  ingredientList.listData = recipes(r).ingredients.map(_.name)
  ingredientList.selectIndices(i)
}
def changeAmount(r: Int, i: Int) {
  val ing = recipes(r).ingredients(i)
  recipes(r) = recipes(r).copy(ingredients = {
    recipes(r).ingredients.patch(i, List(Ingredient(
      ing.name, amountField.text)), 1)
  })
}
```

这里再次使用了 patch，但这次被修补的列表包含一个修订后的食材。

所有这些不同的部分组合成一个单一的脚本。为了帮助你看到它们如何组合在一起，以下是完整的脚本。

```scala
import scala.swing._
import scala.swing.event._
import java.io.PrintWriter
import scala.io.Source

case class Ingredient(name: String, amount: String)
case class Recipe(name: String, ingredients: List[Ingredient], directions: String)

var recipes = Array(Recipe("Pop Tarts", List(Ingredient("Pop Tart", "1 packet")),
  "Toast the poptarts ...\"(or don't.\""))
val recipeList = new ListView(recipes.map(_.name))
val ingredientList = new ListView(recipes(0).ingredients.map(_.name))
val directionsArea = new TextArea(recipes(0).directions)
```

```scala
val ingredientNameField = new TextField(recipes(0).ingredients(0).name)
val amountField = new TextField(recipes(0).ingredients(0).amount)
```

```scala
def setFields(r: Recipe) {
  ingredientList.listData = r.ingredients.map(_.name)
  directionsArea.text = r.directions
  if (r.ingredients.isEmpty) {
    ingredientNameField.text = ""
    amountField.text = ""
  } else {
    ingredientNameField.text = r.ingredients.head.name
    amountField.text = r.ingredients.head.amount
  }
}
```

```scala
def setIngredients(ingr: Ingredient) {
  ingredientNameField.text = ingr.name
  amountField.text = ingr.amount
}
```

```scala
def addIngredient {
  if (!recipeList.selection.items.isEmpty) {
    val index = recipeList.selection.leadIndex
    val oldIngrs = recipes(index).ingredients
    val newIngr = Ingredient("Stuff", "Some")
    recipes(index) = recipes(index).copy(ingredients = oldIngrs :+ newIngr)
    ingredientList.listData = recipes(index).ingredients.map(_.name)
    ingredientList.selectIndices(recipes(index).ingredients.length - 1)
    setIngredients(recipes(index).ingredients.last)
  }
}
```

```scala
def removeIngredient {
  if (!recipeList.selection.items.isEmpty &&
    !ingredientList.selection.items.isEmpty) {
    val rIndex = recipeList.selection.leadIndex
    val iIndex = ingredientList.selection.leadIndex
    val shortIngr = recipes(rIndex).ingredients.patch(iIndex, List(), 1)
    recipes(rIndex) = recipes(rIndex).copy(ingredients = shortIngr)
    ingredientList.listData = recipes(rIndex).ingredients.map(_.name)
    ingredientList.selectIndices(0)
    setIngredients(recipes(rIndex).ingredients.head)
  }
}
```

```scala
val ingredientListPanel = new BorderPanel {
  layout += new GridPanel(1, 2) {
    contents += Button("Add")(addIngredient)
    contents += Button("Remove")(removeIngredient)
  } > BorderPanel.Position.North
  layout += (new ScrollPane(ingredientList)
    > BorderPanel.Position.Center)
}
```

```scala
val ingredientDataPanel = new BorderPanel {
```

