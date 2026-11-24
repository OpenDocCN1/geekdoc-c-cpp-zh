

## 数据抽象与面向对象

在第3章中，我们介绍了数据抽象发展的几个阶段，重点介绍了控制名称可见性的作用域机制。我们从全局变量开始，其生命周期贯穿程序执行。然后我们添加了局部变量，其生命周期仅限于单个子程序的执行；嵌套作用域，允许子程序本身是局部的；以及静态变量，其生命周期贯穿执行，但其名称仅在单个作用域内可见。接下来是模块，允许一组子程序共享一组静态变量；模块类型，允许程序员实例化给定抽象的多个实例；以及类，允许程序员定义相关抽象的家族。

普通模块鼓励一种“管理器”风格的编程，其中模块导出一个抽象类型。模块类型和类允许模块本身成为抽象类型。这种区别在两个方面变得明显。首先，通常从管理器模块导出的显式创建和销毁例程被模块类型实例的创建和销毁所取代。其次，在特定模块实例中调用例程取代了调用期望将导出类型的变量作为参数的通用例程。类在模块即类型方法的基础上，增加了继承机制，允许将新抽象定义为现有抽象的改进或扩展；以及动态方法绑定，允许抽象的新版本显示新改进的行为，即使在期望早期版本的上下文中使用也是如此。类的实例称为对象；基于类的语言和编程技术被称为面向对象。¹

> ¹ 在前几章中，我们非正式地使用“对象”一词来指代几乎任何可以命名的事物。在本章中，我们将仅将其用于指代类的实例。

第3章中介绍的数据抽象机制的阶梯式演进是组织思想的有用方法，但它并不完全反映语言特性的历史发展。特别是，暗示面向对象编程是作为模块的衍生物发展起来的，这是不准确的。

相反，面向对象编程的三个基本概念——封装、继承和动态方法绑定——都源于Simula编程语言，该语言由挪威计算中心的Ole-Johan Dahl和Kristen Nygaard在20世纪60年代中期开发。与现代面向对象语言相比，Simula在封装的数据隐藏部分较弱，而正是在这个领域，Clu、Modula、Euclid及相关语言在20世纪70年代做出了重要贡献。与此同时，继承和动态方法绑定的思想在20世纪70年代期间被Smalltalk采用并改进。

> 2 Kristen Nygaard (1926–2002)作为数学家、计算机语言先驱和社会活动家广受赞誉。他的职业生涯包括在挪威国防研究所、挪威运筹学会、挪威计算中心、奥胡斯大学和奥斯陆大学以及各种劳工、政治和社会组织担任职务。Ole-Johan Dahl (1931–2002)也在挪威国防研究所和奥斯陆大学担任过职务。Nygaard和Dahl是2001年ACM图灵奖获得者。

Smalltalk采用了一种独特的“基于消息”的编程模型，具有动态类型和不寻常的术语与语法。动态类型往往使实现相对较慢，并延迟了错误报告。该语言还紧密集成到图形编程环境中，使其难以跨系统移植。出于这些原因，Smalltalk的使用并不像人们根据其对后续发展的影响所期望的那样广泛。Eiffel、C++、Ada 95、Fortran 2003、Java和C#等语言在很大程度上代表了Smalltalk的继承和动态方法绑定与“主流”命令式语法和语义的重新集成。在另一种思路中，Objective C以相对纯粹、未掺杂的形式结合了Smalltalk风格的消息传递和动态类型，并为对象内操作使用传统的C语法。面向对象在函数式语言中也变得重要，如Common Lisp对象系统（CLOS [Kee89, Ste90, Chap. 28]）和OCaml的对象所示。

最近，动态类型对象在Python和Ruby等语言中获得了新的流行度，而静态类型对象继续出现在Scala和Go等语言中。Swift作为Objective-C的继任者，遵循其前任（实际上也是OCaml）的模式，在其他方面是静态类型语言的基础上分层动态类型对象。

在第10.1节中，我们概述了面向对象编程及其三个基本概念。我们在第10.2节中更详细地考虑封装和数据隐藏。然后我们在第10.3节中考虑对象初始化和终结，在第10.4节中考虑动态方法绑定。在第10.6节（主要在配套网站上）中，我们考虑*多重继承*的主题，其中类是根据多个现有类定义的。正如我们将看到的，多重继承引入了一些特别棘手的语义和实现挑战。最后，在第10.7节中，我们重新审视面向对象的定义，考虑一种语言可以或应该将一切建模为对象的程度。我们的大部分讨论将集中在Smalltalk、Eiffel、C++和Java上，尽管我们也会提及许多其他语言。我们将在第14.4.4节中再次讨论动态类型对象的主题。

### 10.1 面向对象编程

面向对象编程可以被视为一种通过使定义新抽象作为现有抽象的扩展或改进变得容易，从而增强代码重用机会的尝试。作为示例的起点，请考虑一个整数集合，它被实现为记录的双向链表（我们将在第10.1.1节中考虑其他类型对象的集合）。图10.1包含了我们集合元素的C++代码。该示例采用“模块即类型”风格的抽象：每个元素是类list_node的独立对象。该类既包含数据成员（prev、next、head_node和val），也包含子程序成员（predecessor、successor、insert_before和remove）。在许多面向对象语言中，子程序成员称为方法；数据成员也称为字段。C++中的关键字this指当前执行方法所属的对象。在Smalltalk和Objective-C中，等效关键字是self；在Eiffel中是current。

### 示例10.1 C++中的list_node类

### 示例10.2 使用list_node的list类

```
class list {
list_node header;
public:
// no explicit constructor required;
// implicit construction of 'header' suffices
int empty() {
return header.singleton();
}
list_node* head() {
return header.successor();
}
void append(list_node *new_node) {
header.insert_before(new_node);
}
~list() { // destructor
if (!(header.singleton()))
throw new list_err("attempt to delete nonempty list");
};
};
```

要创建一个空列表，可以编写

```
list* my_list_ptr = new list;
```

```
class list_err { // exception
public:
    const char *description;
    list_err(const char *s) {description = s;}
};

class list_node {
    list_node * prev;
    list_node * next;
    list_node * head_node;
public:
    int val; // the actual data in a node
    list_node() { // constructor
        prev = next = head_node = this; // point to self
        val = 0; // default value
    }
    list_node * predecessor() {
        if (prev == this || prev == head_node) return nullptr;
        return prev;
    }
    list_node * successor() {
        if (next == this || next == head_node) return nullptr;
        return next;
    }
    bool singleton() {
        return (prev == this);
    }
    void insert_before(list_node * new_node) {
        if (!new_node->singleton())
            throw new list_err("attempt to insert node already on list");
        prev->next = new_node;
        new_node->prev = prev;
        new_node->next = this;
        prev = new_node;
        new_node->head_node = head_node;
    }
    void remove() {
        if (singleton())
            throw new list_err("attempt to remove node not currently on list");
        prev->next = next;
        next->prev = prev;
        prev = next = head_node = this; // point to self
    }
    ~list_node() { // destructor
        if (!singleton())
            throw new list_err("attempt to delete node still on list");
    }
};
```

图10.1 C++中用于列表节点的简单类。在此示例中，我们设想一个整数列表。

