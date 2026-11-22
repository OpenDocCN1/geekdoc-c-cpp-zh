

以下实现了 item_object 类的对象主体：

```
SQL> CREATE OR REPLACE TYPE BODY item_object IS
  2  CONSTRUCTOR FUNCTION item_object
  3  RETURN SELF AS RESULT IS
  4  /* Declare an instance if called without a parameter. */
  5  item ITEM_OBJECT :=
  6  item_object('Generic Title', 'Generic Subtitle');
  7  BEGIN
  8  /* Instantiate this object type. */
  9  self := item;
 10  RETURN;
 11  END item_object;
 12  CONSTRUCTOR FUNCTION item_object
 13  (item_title VARCHAR2
 14  , item_subtitle VARCHAR2) RETURN SELF AS RESULT IS
 15  BEGIN
 16  /* Instantiate by attribute. */
 17  self.item_title := item_title;
 18  self.item_subtitle := item_subtitle;
 19  RETURN;
 20  END item_object;
 21  STATIC FUNCTION get_item_object
 22  (pv_item_id NUMBER) RETURN ITEM_OBJECT IS
 23  /* Create a local object instance. */
 24  item ITEM_OBJECT;
 25  /* Create a dynamic cursor. */
 26  CURSOR c (cv_item_id NUMBER) IS
 27  SELECT i.item_title, i.item_subtitle
 28  FROM item i
 29  WHERE i.item_id = cv_item_id;
 30  BEGIN
 31  /* Read one row into the object type. */
 32  FOR i IN c (pv_item_id) LOOP
 33  item := item_object(i.item_title,i.item_subtitle);
 34  END LOOP;
 35  RETURN item;
 36  END get_item_object;
 37  MEMBER FUNCTION to_string RETURN VARCHAR2 IS
 38  BEGIN
 39  /* Print an identifying statement. */
 40  RETURN '['||self.item_title||']'||'['||self.item_subtitle||']';
 41  END to_string;
 42  END;
 43  /
```

第 21 至 36 行列出了 get_item_object 静态函数的实现。get_item_object 静态函数使用单个形式参数来查找 item 表中的唯一行。该静态函数使用本地 c 游标中的值来构造 item_object 对象类型的实例，然后将本地 item 实例变量作为返回值返回。

可以使用以下匿名块程序来测试静态方法：

```
BEGIN
dbms_output.put_line(item_object.get_item_object(1050).to_string);
END;
/
```

对对象的调用涉及多个组件选择器。Oracle 将用句点连接多个部分的过程称为属性链。通过引用架构级 item_object 对象类型来调用静态 get_item_object 函数。静态函数调用的结果是对象类型的有效实例，随后可以加上句点并调用 to_string 实例函数。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_501_0.png)

**注意**
to_string 函数调用可以带括号，也可以不带括号，这与普通的独立函数和包函数一样。

它打印

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_501_1.png)

```
[Pirates of the Caribbean] [The Curse of the Black Pearl]
```

本节向您展示了如何声明和实现静态函数。可以使用此方法构建其他静态方法，从而在数据库中利用对象类型。

## 比较对象

比较对象实例在面向对象编程中非常重要。在 Java 编程语言中，为其单一对象层次结构的根节点提供了 equals 方法。良好的编程实践规定，在实现扩展基础对象类型行为的自定义类时，应重写该方法。

Oracle 对象类型没有像扩展 Java 根节点那样可以扩展的根节点。您有一个通过 SQL DDL 语法实现的主模板。Oracle 确实提供了两个预定义的成员函数，即 MAP 和 ORDER。在任何对象类型中，只能实现一个 MAP 或 ORDER 函数。如果尝试同时定义两者，对象类型规范在编译期间会引发 PLS-00154 错误。错误指出：“对象类型只能有 1 个 MAP 或 1 个 ORDER 方法。”MAP 成员函数不采用形式参数，且只能返回 CHAR、DATE、NUMBER 或 VARCHAR2 标量类型。

**提示** 子类不能重写父类中存在的 MAP 或 ORDER 函数。

MAP 成员函数的好处有限。它将您限制为基于标识类实例的单个数字来测试相等性。ORDER 成员函数更灵活，因为它可以采用任何 SQL 数据类型的参数。但是，ORDER 成员函数仅返回 NUMBER 数据类型。参数是优势，而返回类型确实不是劣势。您可能记得，许多内置函数返回数字，以便您可以在 SQL 和 PL/SQL 中使用它们。如果 ORDER 成员函数返回 BOOLEAN 数据类型，它将只允许您在 PL/SQL 中比较对象。

接下来的两个小节演示了如何使用 MAP 和 ORDER 成员函数比较对象。您需要选择最适合自己的方法，但推荐 ORDER 成员函数作为更好的选项。

### 使用 MAP 成员函数进行比较

如前所述，MAP 成员函数针对 CHAR、DATE、NUMBER 或 VARCHAR2 标量数据类型进行验证。当类实例的单个属性值决定它是否等于或大于另一个对象实例时，MAP 成员函数效果最佳。当多个属性或属性关系决定顺序时，MAP 成员函数无法让您轻松对对象进行排序。

可以通过仅声明 CONSTRUCTOR 和 MAP 成员函数来实现一个精简示例。以下声明了 map_comp 对象类型：

```
CREATE OR REPLACE TYPE map_comp IS OBJECT
  ( who VARCHAR2(20)
  , CONSTRUCTOR FUNCTION map_comp
  ( who VARCHAR2) RETURN SELF AS RESULT
  , MAP MEMBER FUNCTION equals RETURN VARCHAR2 )
INSTANTIABLE NOT FINAL;
/
```

MAP 是指定排序操作函数的关键字。MAP 位于实例函数定义之前，如第 5 行所示。map_comp 对象类型的实现如下：

```
CREATE OR REPLACE TYPE BODY map_comp IS
CONSTRUCTOR FUNCTION map_comp
  (who VARCHAR2) RETURN SELF AS RESULT IS
BEGIN
  self.who := who;
  RETURN;
END map_comp;
MAP MEMBER FUNCTION equals RETURN VARCHAR2 IS
BEGIN
  RETURN self.who;
END equals;
END;
/
```

第 8 至 11 行显示了 MAP 函数，它只是返回 MAP_COMP 对象类型的单个属性。测试程序创建了一个以混合字母顺序排列的对象类型集合，然后对项目运行冒泡排序操作以将其按升序排列。代码如下：

```
SQL> DECLARE
  2  /* Declare a collection of an object type. */
  3  TYPE object_list IS TABLE OF MAP_COMP;
  4  /* Initialize four objects in mixed alphabetical order. */
  5  lv_obj1   MAP_COMP := map_comp('Ron Weasley');
  6  lv_obj2   MAP_COMP := map_comp('Harry Potter');
  7  lv_obj3   MAP_COMP := map_comp('Luna Lovegood');
  8  lv_obj4   MAP_COMP := map_comp('Hermione Granger');
  9  /* Define a collection of the object type. */
 10  lv_list   object_list := object_list(lv_obj1,lv_obj2,lv_obj3,lv_obj4);
 11  /* A local subprogram to swap lists A and B */
 12  PROCEDURE swap (a IN OUT MAP_COMP, B IN OUT MAP_COMP) IS
 13    c MAP_COMP;
 14  BEGIN
 15    c := b;
 16    b := a;
 17    a := c;
 18  END swap;
 19  BEGIN
 20  /* A bubble sort. */
 21  FOR i IN 1..lv_obj1.COUNT LOOP
 22    FOR j IN 1..lv_obj1.COUNT LOOP
 23      IF lv_obj1(j).equals = LEAST(lv_obj1(i).equals,lv_obj1(j).equals) THEN
 24        swap(lv_obj1(i), lv_obj1(j));
 25      END IF;
 26    END LOOP;
 27  END LOOP;
 28  /* Print reordered objects. */
 29  FOR i IN 1..lv_obj1.COUNT LOOP
 30    dbms_output.put_line(lv_obj1(i).equals);
 31  END LOOP;
 32  END;
 33  /
```

第 12 至 18 行定义了一个按引用传递的本地交换过程。swap 过程执行冒泡排序。匿名块生成以下输出：

```
Harry Potter
Hermione Granger
Luna Lovegood
Ron Weasley
```

LEAST 函数确定外循环元素的 MAP 成员函数结果是否小于内循环元素。当结果较小时，LEAST 函数会交换值，直到整个集合中最小的值成为集合中的第一个元素，其余元素按升序排列。

