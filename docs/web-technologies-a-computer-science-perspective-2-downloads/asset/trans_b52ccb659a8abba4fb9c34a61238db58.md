

```javascript
// SearchTree.js (part 1)

// Constructor for BTNode objects
function BTNode(value) {
    ...
}

// Constructor for SearchTree objects
function SearchTree() {

/*** Variables ***/
this.root = null;

/*** Methods ***/

// Locate(value) returns a reference to the node
// containing the value if the given value is in the search tree,
// returns null if the search tree is empty,
// and otherwise returns a reference to the node that
// should be this value's parent.
// This method is only intended to be used by other
// methods, not called directly.
this.locate =

function Locate(value) {
    var curr = this.root; // Node currently being visited
    var parent = null; // Parent of current node
    var found = false;

    while (curr != null && curr.value != value) {
        parent = curr; // Remember parent nodes

        if (value < curr.value) {
            curr = parent.left;
        }
        else {
            curr = parent.right;
        }
    }

    // If curr is null, we did not locate the value.
    // Return parent (which is null if tree is empty) instead.
    if (curr == null) {
        curr = parent;
    }

    return curr;
};
}
```

图 4.14 用于创建二叉搜索树的程序的初始部分。

insert() 方法首先搜索要插入的值，如果未找到该值，则创建一个 BTNode（使用图 4.13 中的构造函数）。然后它将此节点插入到适当位置，以便树保留前一段中描述的二叉搜索属性。两种方法都依赖于另一个名为 locate() 的方法，该方法在树中执行值的实际搜索，并返回一个值，该值要么指示搜索

```javascript
// SearchTree.js (part 2)

// insert(value) adds the given value to the search
// tree if it is not already present.
this.insert =
function insert(value) {
  // Search for location of value or its parent
  var location = this.locate(value);

  // If value is not present (Location is non-null
  // and location.value is not same as given value),
  // then create a node containing the value
  // and insert it at the appropriate location.
  var node = new BTNode(value);
  if (location === null) { // Empty tree
    this.root = node;
  }
  else if (location.value !== value) { // location is parent
    if (value < location.value) {
      location.left = node;
    }
    else {
      location.right = node;
    }
  };
}

// search(value) returns true iff the given value is
// present in the tree
this.search =
function search(value) {
  // Search for location of value or its parent
  var location = this.locate(value);

  // Found value iff location is not null and value
  // of location is the given value
  return location !== null && location.value === value;
};
```

图 4.15 二叉搜索树程序构造函数的其余部分。

成功，或提供可用于将值插入树中适当位置的信息。图 4.16 随后展示了构建树、向树中插入值以及搜索树的代码。运行此代码时，将指示值 12 包含在树中，但 6 不包含在内。

此程序说明了几点。首先，请注意，方法可以像任何其他函数一样声明局部变量（例如 locate() 中的 curr），并且这些变量在方法中的引用方式与在普通函数中相同。

```javascript
// SearchTree.js (part 3)

// Create a search tree and insert values
var tree = new SearchTree();
tree.insert(7);
tree.insert(3);
tree.insert(12);
tree.insert(12); // Try inserting a second time

// Search the tree
window.alert("Search for 12 produces " + tree.search(12));
window.alert("Search for 6 produces " + tree.search(6));
```

图 4.16 用于使用二叉搜索树构造函数并在构造的树对象上调用方法的代码。

其次，请注意，如果一个方法（例如 `insert()`）想要调用同一对象的另一个方法（例如 `locate()`），则调用必须加上 `this` 前缀。否则，脚本引擎会将不带前导 `this` 的调用（例如 `locate(value)`）解释为对常规函数的调用，而不是对方法的调用。第三，请注意，虽然 `locate()` 旨在仅由 `SearchTree` 对象内的其他方法调用，但 JavaScript 中没有私有声明来强制执行此意图。由于大多数 JavaScript 程序都很小，与 Java 和 C++ 相比，这种简化是一种合理的权衡。

虽然图 4.16 中的测试程序对节点使用整数值，但请注意，`SearchTree` 和 `BTNode` 对象可以容纳任何类型的值。事实上，不同类型的值可以存储在单个 `SearchTree` 中，因为 JavaScript 的比较运算符（`<`、`<=` 等）可用于比较任意数据类型，如第 4.7 节所述。但是，请注意，由于代码使用非严格相等运算符 `!=` 和 `==`，属于两种不同数据类型的值可能映射到同一个节点。例如，如果将语句

```javascript
window.alert('Search for "3" produces ' + tree.search("3"));
```

添加到 `SearchTree.js` 程序的末尾，则此搜索将求值为 true，即使树中没有节点包含字符串值 `3`。我们可以通过在涉及 `BTNode` 的 value 属性的比较中使用严格相等运算符 `===` 和 `!==` 来替代非严格运算符，从而避免此效果。

## 4.11 数组

我们之前了解到，所有对象属性都可以使用类似数组的表示法来访问，因此对象可以被视为关联数组。此外，JavaScript 提供了一个名为 `Array` 的原生函数对象，可用于构建具有特殊数组特性并继承许多面向数组方法的对象。在本节中，我们将了解更多关于创建和使用 `Array` 实例的内容，我们将简单地将其称为 `arrays`。

### 4.11.1 创建数组

创建数组的一种方法是直接在不带参数的调用中使用 Array 构造函数：

```javascript
var ary1 = new Array();
```

或者，可以通过向 Array 构造函数提供两个或多个参数来构造并初始化带有值的数组：

```javascript
var ary2 = new Array(4, true, "OK");
```

执行此语句后，ary2[0] 将具有 Number 值 4，ary2[1] 将具有 Boolean 值 true，ary2[2] 将具有 String 值 "OK"。请记住，数组表示法只是在 JavaScript 中指定属性名称的一种方式。因此，诸如 ary2[0] 之类的表达式求值为变量 ary2 引用的对象中名为 0（由单个数字字符组成的字符串）的属性的值。另一方面，尝试执行表达式 ary2.0 会在 JavaScript 中生成语法错误。这是因为点表示法中属性名称必须使用标识符，而标识符的语法规则要求它们不能以数字字符开头。但是，可用于属性的实际名称没有此类限制：任何字符串都可以使用。

我将把数组对象中名称是自然数字符串表示的属性称为数组的元素。因此，在第二个示例中，ary2 在执行 Array 构造函数后立即具有三个元素。数组对象还可以具有其他非元素属性。事实上，每个数组对象都会自动获得一个名为 length 的特殊属性。当使用不带参数的构造函数构造数组时（如第一个示例中的 ary1），length 的值将为 0。当使用两个或多个参数构造时，length 将设置为参数的数量。因此，在创建变量 ary2 的语句之后，ary2.length 将具有值 3。我们将在下一节中详细介绍此属性。

创建和初始化数组并产生与前一个示例相同结果的另一种方法是

```javascript
var ary3 = [4, true, "OK"];
```

本示例中赋值号右侧的此类表达式称为数组初始化器。这本质上是一种简写，会为我们隐式调用 Array 构造函数。

JavaScript 数组的元素可以是任何 JavaScript 值，包括其他 Array 实例。此功能可用于创建多维数组。例如，创建二维数组的一种方法是

```javascript
// array2d.js
var ttt = [ ["X", "0", "0" ],
            [ "0", "X", "0" ],
            [ "0", "X", "X" ] ];
```

