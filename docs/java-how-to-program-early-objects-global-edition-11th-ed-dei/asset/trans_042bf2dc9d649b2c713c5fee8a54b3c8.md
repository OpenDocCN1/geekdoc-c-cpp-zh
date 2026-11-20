
- Java 在声明和创建泛型类型变量和对象的语句中，使用 <> 表示法支持类型推断。
- Iterator 方法 hasNext (p. 710) 用于确定 Collection 是否包含另一个元素。方法 next 返回对 Collection 中下一个对象的引用，并推进 Iterator。
- List (p. 714) 是按顺序排列的元素的 Collection，可以包含重复元素。
- 方法 subList (p. 714) 返回 List 的一个视图。对该视图所做的更改也会应用到 List。
- 方法 clear (p. 714) 从 List 中移除元素。
- 方法 toArray (p. 714) 将集合的内容作为数组返回。

## 第 16.7 节 集合方法
- 算法 sort (p. 716)、binarySearch、reverse (p. 722)、shuffle (p. 720)、fill (p. 722)、copy 作用于 Lists。算法 min 和 max (p. 722) 作用于 Collections。
- 算法 addAll 将数组中的所有元素追加到集合中 (p. 725)，frequency (p. 726) 计算集合中等于指定元素的元素个数，disjoint (p. 726) 确定两个集合是否有共同元素。
- 算法 min 和 max 查找集合中最小和最大的项。
- Comparator 接口 (p. 717) 提供了一种按非自然顺序对 Collection 元素进行排序的方法。
- Collections 方法 reverseOrder (p. 717) 返回一个 Comparator 对象，可与 sort 一起用于按逆序对集合元素进行排序。
- 算法 shuffle (p. 720) 随机排序 List 的元素。
- 算法 binarySearch (p. 724) 在已排序的 List 中定位键。

## 第 16.8 节 类 PriorityQueue 和接口 Queue
- 接口 Queue (p. 727) 扩展接口 Collection，并为队列中元素的插入、删除和检查提供额外操作。
- PriorityQueue (p. 727) 实现接口 Queue，并按元素的自然顺序或传递给构造函数的 Comparator 对象对元素进行排序。
- PriorityQueue 方法 offer (p. 727) 按优先级顺序在适当位置插入元素。方法 poll (p. 727) 移除优先级队列中优先级最高的元素。方法 peek (p. 727) 获取优先级队列中优先级最高元素的引用。方法 clear (p. 727) 移除优先级队列中的所有元素。方法 size (p. 727) 获取优先级队列中的元素个数。

## 第 16.9 节 集合
- Set (p. 728) 是一个不包含重复元素的无序 Collection。HashSet (p. 728) 将其元素存储在哈希表中。TreeSet (p. 728) 将其元素存储在树中。
- 接口 SortedSet (p. 729) 扩展 Set，表示按排序顺序维护其元素的集合。类 TreeSet 实现 SortedSet。
- TreeSet 方法 headSet (p. 730) 获取包含小于指定元素的元素的 TreeSet 视图。方法 tailSet (p. 730) 获取包含大于或等于指定元素的元素的 TreeSet 视图。对这些视图所做的任何更改都会应用到原始 TreeSet。

## 第 16.10 节 映射
- Maps (p. 731) 存储键值对且不能包含重复键。HashMaps (p. 731) 将元素存储在哈希表中，TreeMaps (p. 731) 将元素存储在树中。
- HashMap 接受两个类型参数——键的类型和值的类型。
- HashMap 方法 put (p. 734) 向 HashMap 添加一个键值对。方法 get (p. 734) 定位与指定键关联的值。方法 isEmpty (p. 734) 确定映射是否为空。
- HashMap 方法 keySet (p. 734) 返回一组键。HashMap 方法 size (p. 734) 返回 Map 中键值对的数量。
- 接口 SortedMap (p. 731) 扩展 Map，表示按排序顺序维护其键的映射。类 TreeMap 实现 SortedMap。

## 第 16.11 节 同步集合
- 集合框架中的集合是不同步的。为可由多个线程同时访问的集合提供同步包装器 (p. 735)。

## 第 16.12 节 不可修改集合
- 如果尝试修改集合，不可修改集合包装器 (p. 735) 会抛出 UnsupportedOperationExceptions (p. 714)。

## 第 16.13 节 抽象实现
- 集合框架提供了集合接口的各种抽象实现，你可以基于这些实现快速构建完整的自定义实现。

## 第 16.14 节 Java SE 9：不可变集合的便捷工厂方法
- Java SE 9 为接口 List、Set 和 Map 添加了新的静态便捷工厂方法，使你能够创建小型不可变集合——创建后无法修改。
- 便捷工厂方法返回真正不可变且针对存储小型集合进行了优化的自定义集合对象。
- List 便捷工厂方法创建一个不可变 List。
- List 方法 of 为包含零到十个元素的 List 提供重载，并提供一个可以接收任意数量元素的额外重载。返回的 List 的元素保证与方法 of 的参数顺序相同。
- Set 便捷工厂方法创建一个不可变 Set。
- Set 方法 of 为包含零到十个元素的 Set 提供重载，并提供一个可以接收任意数量元素的额外重载。
- 便捷工厂方法返回的 Set 的迭代顺序未指定。
- Map 便捷工厂方法 of 创建一个不可变 Map。
- Map 方法 of 为包含零到十个键值对的 Map 提供重载。每对参数表示一个键值对。
- 便捷工厂方法返回的 Map 中的键的迭代顺序未指定。
- 对于包含超过十个键值对的 Map，Map 便捷工厂方法 ofEntries 创建一个不可变 Map。传递给此方法的每个参数都是对 Map 的静态方法 entry 的调用结果，该方法创建并返回表示一个键值对的 Map.Entry 对象。

## 自我复习练习
- 16.1 在以下每个语句中填空：
  - a) ______ 用于遍历集合，并在遍历期间从集合中移除元素。
  - b) 可以使用 List 中元素的 ______ 来访问该元素。
  - c) 假设 myArray 包含对 Double 对象的引用，当语句 "myArray[0] = 1.25;" 执行时，会发生 ______。
  - d) 类 ______ 提供可动态调整大小的类数组数据结构的功能。
  - e) 你可以使用 ______ 创建一个集合，该集合向其他人提供只读访问，同时允许你自己进行读写访问。
  - f) 假设 myArray 包含对 Double 对象的引用，当语句 "double number = myArray[0];" 执行时，会发生 ______。
  - g) Collections 算法 ______ 确定两个集合是否有共同元素。

- 16.2 判断每个陈述是真还是假。如果为假，请解释原因。
  - a) 原始类型的值可以直接存储在集合中。
  - b) Set 可以包含重复值。
  - c) Map 可以包含重复键。
  - d) LinkedList 可以包含重复值。
  - e) Collections 是一个接口。
  - f) 迭代器可以移除元素。
  - g) 在哈希中，随着负载因子增加，冲突的机会会减少。
  - h) PriorityQueue 允许 null 元素。

## 自我复习练习答案
16.1 a) Iterator. b) index. c) autoboxing. d) ArrayList. e) unmodifiable wrapper. f) auto-unboxing. g) disjoint.

- 16.2 a) 到 h) 的答案：
  - a) 错误。向集合中添加原始类型时会发生自动装箱，这意味着原始类型被转换为其对应的包装类。
  - b) 错误。Set 不能包含重复值。
  - c) 错误。Map 不能包含重复键。
  - d) 正确。
  - e) 错误。Collections 是一个类；Collection 是一个接口。
  - f) 正确。
  - g) 错误。随着负载因子增加，相对于总槽位数可用的槽位减少，因此冲突的机会会增加。
  - h) 错误。尝试插入 null 元素会导致 NullPointerException。

## 练习
- 16.3 定义以下每个术语：
  - a) Collection
  - b) Collections
  - c) Comparator
  - d) List
  - e) load factor
  - f) collision
