

- 链表特别适合用于创建两种常见的列表：
  - 栈：栈是一种列表，其中项目只能从列表的前端添加和检索。
  - 队列：队列是一种列表，其中项目始终添加到列表的末尾，且始终从列表的前端检索。

数组对于栈和队列所需的那种处理效率极低。（您可以在第 IV 卷第 5 章中看到如何使用链表创建栈和队列的示例。）

然而，天下没有免费的午餐。链表的灵活性是有代价的：与数组相比，链表需要更多内存，并且在简单的顺序访问方面速度更慢。

与 ArrayList 类一样，LinkedList 类有多个构造函数和大量方法。供您参考，表 4-1 列出了 LinkedList 类的构造函数和方法。

![](img/a7a3ea72276c112c1453bb006c12f3e8_434_0.png)

| 构造函数 | 说明 |
| :--- | :--- |
| LinkedList() | 创建一个空链表。 |
| LinkedList(Collection c) | 创建一个链表，并将指定集合中的所有元素复制到新链表中。 |
| 方法 | 说明 |
| add(Object element) | 将指定对象添加到链表的末尾。如果在创建链表时指定了类型，则该对象必须是正确的类型。 |
| add(int index, Object element) | 将指定对象添加到链表的指定索引位置。如果在创建链表时指定了类型，则该对象必须是正确的类型。 |
| addAll(Collection c) | 将指定集合的所有元素添加到此链表中。 |
| addAll(int index, Collection c) | 将指定集合的所有元素添加到此链表的指定索引位置。 |
| addFirst(Object element) | 将指定对象插入列表的开头。如果在创建链表时指定了类型，则该对象必须是正确的类型。 |
| addLast(Object element) | 将指定对象添加到列表的末尾。该方法的功能与 add 方法相同。如果在创建链表时指定了类型，则该对象必须是正确的类型。 |
| clear() | 从链表中删除所有元素。 |
| clone() | 返回链表的副本。副本中包含的元素与原始链表中的元素是相同的对象实例。 |
| contains(Object elem) | 返回一个布尔值，指示指定对象是否在链表中。 |
| containsAll(Collection c) | 返回一个布尔值，指示此链表是否包含指定集合中的所有对象。 |
| descendingIterator() | 返回一个迭代器，该迭代器从链表的末尾向开头逐步移动。 |
| element() | 从列表中检索第一个元素。（该元素不会被删除。） |
| get(int index) | 返回列表中指定位置的对象。 |
| getFirst() | 返回列表中的第一个元素。如果列表为空，则抛出 NoSuchElementException。 |
| getLast() | 返回列表中的最后一个元素。如果列表为空，则抛出 NoSuchElementException。 |
| indexOf(Object elem) | 返回指定对象在列表中首次出现的索引位置。如果对象不在列表中，则返回 -1。 |
| isEmpty() | 返回一个布尔值，指示链表是否为空。 |
| iterator() | 返回链表的迭代器。 |
| lastIndexOf(Object elem) | 返回指定对象在链表中最后一次出现的索引位置。如果对象不在列表中，则返回 -1。 |
| offer(Object elem) | 将指定对象添加到列表的末尾。该方法返回一个布尔值，该值始终为 true。 |
| offerFirst(Object elem) | 将指定对象添加到列表的前端。该方法返回一个布尔值，该值始终为 true。 |
| offerLast(Object elem) | 将指定对象添加到列表的末尾。该方法返回一个布尔值，该值始终为 true。 |
| peek() | 返回（但不删除）列表中的第一个元素。如果列表为空，则返回 null。 |
| peekFirst() | 返回（但不删除）列表中的第一个元素。如果列表为空，则返回 null。 |
| peekLast() | 返回（但不删除）列表中的最后一个元素。如果列表为空，则返回 null。 |
| poll() | 检索第一个元素并将其从列表中删除。它返回检索到的元素，或者如果列表为空，则返回 null。 |
| pollFirst() | 检索第一个元素并将其从列表中删除。它返回检索到的元素，或者如果列表为空，则返回 null。 |
| pollLast() | 检索最后一个元素并将其从列表中删除。它返回检索到的元素，或者如果列表为空，则返回 null。 |
| pop() | 从此列表表示的堆栈中弹出一个元素。 |
| push(Object elem) | 将一个元素推入此列表表示的堆栈中。 |
| remove() | 检索第一个元素并将其从列表中删除。它返回检索到的元素。如果列表为空，则抛出 NoSuchElementException。 |
| remove(int index) | 删除指定索引处的对象并返回被删除的元素。 |
| remove(Object elem) | 从列表中删除一个对象。请注意，如果多个元素引用同一对象，此方法仅删除其中一个。它返回一个布尔值，指示该对象是否在列表中。 |
| removeAll(Collection c) | 从此链表中删除指定集合中的所有对象。 |
| removeFirst() | 检索第一个元素并将其从列表中删除。它返回检索到的元素。如果列表为空，则抛出 NoSuchElementException。 |
| removeFirstOccurrence(Object elem) | 查找列表中 elem 的第一次出现，并从此列表中删除该出现。如果列表没有这样的出现，则返回 false。 |
| removeLast() | 检索最后一个元素并将其从列表中删除。它返回检索到的元素。如果列表为空，则抛出 NoSuchElementException。 |
| removeLastOccurrence(Object elem) | 查找列表中 elem 的最后一次出现，并从此列表中删除该出现。如果列表没有这样的出现，则返回 false。 |
| retainAll(Collection c) | 从此链表中删除不在指定集合中的所有对象。 |
| set(int index, Object elem) | 将指定元素设置为指定对象。之前位于该位置的元素将作为方法的返回值返回。 |
| size() | 返回列表中的元素数量。 |
| toArray() | 将链表的元素作为元素数组（Object[]）返回。 |
| toArray(type[] array) | 将链表的元素作为类型与通过参数传递的数组相同的数组返回。 |

浏览这些方法时，您会发现几个看起来功能相同的方法。这些相似的方法通常有细微差别。例如，getFirst 和 peek 方法都会在不删除元素的情况下返回列表中的第一个元素。唯一的区别是当列表为空时会发生什么。在这种情况下，getFirst 会抛出异常，而 peek 会返回 null。

