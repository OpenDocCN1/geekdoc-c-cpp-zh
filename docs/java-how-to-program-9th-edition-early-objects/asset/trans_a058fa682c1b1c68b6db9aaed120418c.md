

- 算法 addAll 将数组中的所有元素追加到集合中（第 851 页），frequency（第 851 页）计算集合中等于指定元素的元素个数，disjoint（第 851 页）判断两个集合是否有公共元素。
- 算法 min 和 max 查找集合中的最小项和最大项。
- Comparator 接口（第 842 页）提供了一种按非自然顺序对 Collection 元素进行排序的方法。
- Collections 方法 reverseOrder（第 843 页）返回一个 Comparator 对象，可与 sort 一起用于按逆序对集合元素进行排序。
- 算法 shuffle（第 845 页）随机排列列表的元素。
- 算法 binarySearch（第 849 页）在已排序列表中定位对象。

## 第 20.8 节 java.util 包的 Stack 类

类 Stack（第 853 页）扩展 Vector。Stack 方法 push（第 854 页）将其参数添加到栈顶。方法 pop（第 855 页）移除栈顶元素。方法 peek 返回对栈顶元素的引用而不移除它。Stack 方法 isEmpty（第 855 页）判断栈是否为空。

## 第 20.9 节 PriorityQueue 和 Queue 接口

- Queue 接口（第 832 页）扩展 Collection 接口，并提供用于在队列中插入、移除和检查元素的附加操作。
- PriorityQueue（第 855 页）实现 Queue 接口，并按元素的自然顺序或传递给构造函数的 Comparator 对象对元素进行排序。
- PriorityQueue 方法 offer（第 855 页）根据优先顺序在适当位置插入元素。方法 poll（第 855 页）移除优先级队列中优先级最高的元素。方法 peek 获取优先级队列中优先级最高元素的引用。方法 clear（第 855 页）移除优先级队列中的所有元素。方法 size（第 855 页）获取优先级队列中的元素个数。

## 第 20.10 节 Sets

- Set（第 832 页）是一个不包含重复元素的无序 Collection。HashSet（第 856 页）将其元素存储在哈希表中。TreeSet（第 856 页）将其元素存储在树中。
- SortedSet 接口（第 857 页）扩展 Set，表示一个按排序顺序维护其元素的集合。类 TreeSet 实现 SortedSet。
- TreeSet 方法 headSet（第 858 页）获取包含小于指定元素的元素的 TreeSet 视图。方法 tailSet（第 859 页）获取包含大于或等于指定元素的元素的 TreeSet 视图。对这些视图所做的任何更改都会应用到原始 TreeSet。

## 第 20.11 节 Maps

- Maps（第 859 页）存储键值对，且不能包含重复键。HashMap（第 859 页）和 Hashtable（第 859 页）将元素存储在哈希表中，TreeMap（第 859 页）将元素存储在树中。
- HashMap 接受两个类型参数——键的类型和值的类型。
- HashMap 方法 put（第 862 页）向 HashMap 添加一个键值对。方法 get（第 862 页）定位与指定键关联的值。方法 isEmpty（第 863 页）判断映射是否为空。
- HashMap 方法 keySet（第 862 页）返回键的集合。Map 方法 size（第 863 页）返回 Map 中的键值对数量。
- SortedMap 接口（第 859 页）扩展 Map，表示一个按排序顺序维护其键的映射。类 TreeMap 实现 SortedMap。

## 第 20.12 节 Properties 类

- Properties 对象（第 863 页）是 Hashtable 的持久子类。
- Properties 无参构造函数创建一个空的 Properties 表。一个重载构造函数接收包含默认属性值的 Properties 对象。
- Properties 方法 setProperty（第 863 页）指定与其键参数关联的值。方法 getProperty（第 863 页）定位作为参数指定的键的值。方法 store（第 865 页）将 Properties 对象的内容保存到指定的 OutputStream。方法 load（第 865 页）从指定的 InputStream 恢复 Properties 对象的内容。

## 第 20.13 节 同步集合

- 集合框架中的集合是不同步的。为可被多个线程同时访问的集合提供了同步包装器（第 866 页）。

## 第 20.14 节 不可修改集合

- 如果尝试修改集合，不可修改集合包装器（第 866 页）将抛出 UnsupportedOperationExceptions（第 839 页）。

## 第 20.15 节 抽象实现

集合框架提供了集合接口的各种抽象实现，你可以基于它们快速构建完整的自定义实现。

## 自测练习

### 20.1 在以下每个陈述中填空：

- a) ______ 用于遍历集合，并在迭代过程中从集合中移除元素。
- b) 可以通过元素的 ______ 访问 List 中的元素。
- c) 假设 myArray 包含对 double 对象的引用，当语句 "myArray[ 0 ] = 1.25;" 执行时，会发生 ______。
- d) Java 类 ______ 和 ______ 提供可动态调整大小的类数组数据结构的功能。
- e) 如果不指定容量增量，系统每次需要额外容量时都会 ______ Vector 的大小。
- f) 你可以使用 ______ 创建一个集合，该集合对其他人提供只读访问，同时允许你自己进行读/写访问。
- g) 假设 myArray 包含对 double 对象的引用，当语句 "double number = myArray[ 0 ];" 执行时，会发生 ______。
- h) Collections 算法 ______ 判断两个集合是否有公共元素。

### 20.2 判断每个陈述是真是假。如果为假，请解释原因。

- a) 基本类型的值可以直接存储在集合中。
- b) Set 可以包含重复值。
- c) Map 可以包含重复键。
- d) LinkedList 可以包含重复值。
- e) Collections 是一个接口。
- f) 迭代器可以移除元素。
- g) 在哈希中，随着负载因子增加，冲突的概率会降低。
- h) PriorityQueue 允许 null 元素。

## 自测练习答案

20.1 a) Iterator。b) index。c) autoboxing。d) ArrayList, Vector。e) double。f) unmodifiable wrapper。g) auto-unboxing。h) disjoint。

- 20.2
  - a) 假。向集合中添加基本类型时会发生自动装箱，这意味着基本类型被转换为其对应的包装类。
  - b) 假。Set 不能包含重复值。
  - c) 假。Map 不能包含重复键。
  - d) 真。
  - e) 假。Collections 是一个类；Collection 是一个接口。
  - f) 真。
  - g) 假。随着负载因子增加，相对于槽位总数，可用槽位减少，因此冲突的概率增加。
  - h) 假。尝试插入 null 元素会导致 NullPointerException。

## 练习

### 20.3
定义以下每个术语：
- a) Collection
- b) Collections
- c) Comparator
- d) List
- e) load factor
- f) collision
- g) 哈希中的空间/时间权衡
- h) HashMap

### 20.4
简要说明类 Vector 中以下每个方法的操作：
- a) add
- b) set
- c) remove
- d) removeAllElements
- e) removeElementAt
- f) firstElement
- g) lastElement
- h) contains
- i) indexOf
- j) size
- k) capacity

### 20.5
解释为什么向当前大小小于其容量的 Vector 对象插入额外元素是一个相对较快的操作，以及为什么向当前大小等于容量的 Vector 对象插入额外元素是一个相对较慢的操作。

### 20.6
通过扩展类 Vector，Java 的设计师能够快速创建类 Stack。这种继承的使用有哪些负面影响，特别是对于类 Stack？

### 20.7
简要回答以下问题：
- a) Set 和 Map 之间的主要区别是什么？
- b) 向集合中添加基本类型（例如 double）值时会发生什么？
- c) 可以不使用 Iterator 打印集合中的所有元素吗？如果可以，如何操作？

### 20.8
简要说明以下每个与 Iterator 相关的方法的操作：
- a) iterator
- b) hasNext
- c) next

### 20.9
简要说明类 HashMap 中以下每个方法的操作：
- a) put

