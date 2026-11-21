

GreaterThan(CompoundValue, CompoundValue)
项大于。

GreaterThanOrEqual(CompoundValue, CompoundValue)
项大于或等于。

Inequality(CompoundValue, CompoundValue)
项的不等式。

LessThan(CompoundValue, CompoundValue)
项小于。

LessThanOrEqual(CompoundValue, CompoundValue)
项小于或等于。

## 属性

- AsTerm
  返回此值的项表示。

- Sort
  返回此值的排序（抽象类型）。

## 注释

A `CompoundValue` 类似于 .NET `struct`，但与 `struct` 不同，`CompoundValue` 的子类型可以实现树结构。按构造，此类值可以是递归的，但必须没有循环。（从数学逻辑的角度来看，此类型的值可以被视为一个项，其函数符号是类型，其参数是字段值。）

`CompoundValues` 常用于建模抽象状态。只要实际可行，就应该使用它们而不是可变类，因为它们可以减少比较两个程序状态是否相等时所需的分析量。它们还倾向于促进清晰的风格，因为它们是只读数据结构。因此可以避免别名更新。

不变量：所有字段值（由 `FieldValues` 方法返回）必须具有固定顺序，并包含满足谓词 `IsAbstractValue(Object)` 的 `IComparable` 类型元素。此类的所有子类型的字段必须是 `readonly`。此不变量适用于 `CompoundValue` 的子类型，例如下面描述的集合类型。集合类型的类型参数 `T` 必须支持接口 `IComparable`。

## A.2.2 集合

`Set<T>`

不同值的无序集合。此类型是不可变的，并使用结构相等性。Add/remove 操作返回一个新集合。

### 语法

```
public sealed class Set<T> : CollectionValue<T>
```

### 构造函数

Set<T>()
构造一个类型 T 的空集合。应使用静态字段 Set<T>.EmptySet 而不是此构造函数。

Set<T>(IEnumerable<T>)
构造一个包含所有枚举元素的集合。

Set<T>(T[])
从参数列表中给定的元素构造一个集合。

### 方法

以下条目描述了此类型的一些方法。库文档中描述了更多方法。

Add(T)
返回一个集合，包含当前集合的所有元素，加上作为参数给出的值。

BigIntersect(Set<Set<T>>)
（静态方法。）分布式交集。返回参数值中包含的所有集合的交集；即，结果包含所有集合中共享的元素。

BigUnion(Set<Set<T>>)
（静态方法。）分布式集合并集。返回一个包含参数值中每个集合的所有元素的集合。

Choose()
使用内部选择从当前集合中选择一个任意值。

Contains(T)
测试给定元素是否在集合中。

Difference(Set<T>)
集合差集。与运算符 - 相同。

Exists(Predicate<T>)
存在量化。如果谓词对当前集合中至少一个元素成立，则返回 true。

ExistsOne(Predicate<T>)
唯一量化。如果谓词对集合中恰好一个元素成立，则返回 true，否则返回 false。

Forall(Predicate<T>)
全称量化。如果谓词对集合中所有元素成立，则返回 true，否则返回 false。

Intersect(Set<T>)
集合交集。与运算符 * 相同。这是当前集合和作为参数给出的集合共享的所有元素的集合。

IsProperSubsetOf(Set<T>)
真超集关系。

IsProperSupersetOf(Set<T>)
真子集关系。

IsSubsetOf(Set<T>)
子集关系。

IsSupersetOf(Set<T>)
超集关系。

Maximum()
返回在由 Compare-Values(Object, Object) 定义的项顺序下集合中的最大值。

Minimum()
返回在由 Compare-Values(Object, Object) 定义的项顺序下集合中的最小值。

Reduce<>(Reducer<T, S>, S)
迭代应用归约函数将集合映射为单个汇总值。

Remove(T)
返回一个包含此集合中除参数给出的值以外的每个元素的集合。如果值不在此集合中，则返回此集合。

Union(Set<T>)
与运算符 +（集合并集）相同。

等等...

库文档中描述了更多方法。

### 属性

以下条目描述了此类型的一些属性。库文档中描述了更多属性。

#### Count

返回集合中的元素数量（也称为集合的基数）。

IsEmpty
如果集合没有元素，则返回 true。否则返回 false。

等等...

### 字段

EmptySet
（静态。）排序 τ 的空集。

### 注释

Set 是不可变类型。Add/remove 操作返回一个新集合。相等性比较使用 Object.Equals。

正式地说，此数据类型表示一个对 (elementType, untyped set of values)，其中元素类型由类型参数 τ 给出。因此，集合仅在具有相同的排序（元素类型）并包含相同元素时才相等。例如，Set<int>.EmptySet != Set<string>.EmptySet。

## A.2.3 映射

Map<T, S>
键到值的有限映射。此类型是不可变的，并使用结构相等性。Add/remove 操作返回一个新映射。

### 语法

```
public sealed class Map<T, S> : CollectionValue<Pair<T, S>>
```

### 构造函数

以下条目描述了此类型的一些构造函数。库文档中描述了更多构造函数。

- Map<T, S>()
  默认构造函数。首选静态字段 Map<T, S>.EmptyMap，并应使用它而不是此构造函数。

- Map<T, S>(T, S)
  从作为参数给出的键和值创建一个映射。

- Map<T, S>(IEnumerable<Pair<T, S>>)
  从键值对创建一个映射。

- Map<T, S>(Pair<T, S>[])
  使用键/值对的参数数组创建一个映射。

等等...

### 方法

以下条目描述了此类型的一些方法。库文档中描述了更多方法。

- Add(T, S)
  生成一个映射，包含当前映射的所有键/值对，加上给定的键/值对。

- Add(Pair<T, S>)
  生成一个映射，包含当前映射的所有键/值对，加上给定的键/值对。

- Contains(Pair<T, S>)
  测试给定的键/值对是否在当前映射中。如果要检查给定键是否在映射中，请改用 ContainsKey(T)。

- ContainsKey(T)
  如果映射包含给定键，则返回 true，否则返回 false。

- Difference(Map<T, S>)
  映射差集。返回当前映射中不在作为参数给出的映射中的所有键/值对。如果两个映射共享键，则对应的值必须相同，否则将引发异常。这与 C# 中缀运算符 - 相同。

- Override(T, S)
  映射覆盖。返回一个与当前映射具有相同键/值对的映射，加上参数给出的键/值对。如果键在当前映射中存在，则结果中该键的值将是此方法第二个参数的值。

- Override(Map<T, S>)
  映射覆盖。返回包含作为参数给出的映射 s 的所有键/值对以及当前映射中在 s 中没有对应键的那些键/值对的映射。换句话说，此操作以给予 s 优先级的方式组合当前映射和 s。

- Override(Pair<T, S>)
  映射覆盖。返回包含当前映射的所有键/值对以及作为参数给出的键/值对 a 的映射，但如果 a 的键在当前映射中，则 a 的值将替换（即覆盖）结果中来自当前映射的对应值。

- Remove(Pair<T, S>)
  返回一个与当前映射具有相同键/值对的映射，但不包括作为参数给出的键/值对。如果键在当前映射中存在但关联了不同的值，则将引发异常。

