

该字符串需要传递到该堆内存中。如果未对指针进行测试，尝试向预期内存分配数据可能会导致运行时程序失败，因为堆内存资源可能已耗尽。完整的方法定义如下。

```
Astring::Astring ( char* strg )
{ if ( aPtr = new char [strlen(strg) + 1])
    strcpy ( aPtr, strg );
else
{ cout << "Insufficient virtual memory" << endl;
    exit (1);
}
}
```

在重载构造函数中，我们看到调用了 <cstring> 库中的两个函数。第一个是 strlen。该函数接受一个指向要检查的字符串的指针作为参数，然后计算字符串中驻留的非空字符数。此后，在使用 new 运算符时，我们将 1 加到该计数上，以便第二个函数 strcpy 能够获得足够的堆内存来将字符串移动到其新位置，并用空字符将其终止。请注意，new 运算符为字符数组分配空间。执行重载构造函数的结果也会在调用方调用 getPointerToString 方法时由调用方进行测试。

该类的拷贝构造函数会根据一个先前存在的 Astring 对象（作为参数）生成一个新的 Astring 对象。拷贝构造函数有两种可能的版本，但类定义中只允许有一个拷贝构造函数。程序员需要决定哪个版本适用于该应用程序。

## 17.2.1 浅拷贝

第一种拷贝构造函数称为浅拷贝。这种拷贝构造函数通常不为字符串类定义。该构造函数仅提供一个新的 Astring 对象，它是原始 Astring 对象的精确副本。因此，原始对象中的指向字符的数据成员会被精确复制到新实例化的对象中。结果是，两个对象都引用堆内存中完全相同的字符串。因此，如果一个对象随后修改了字符串的内部内容，另一个对象将能够立即看到这些修改。该拷贝构造函数的完整方法定义如下。

```
Astring::Astring ( Astring& a )
{
 aPtr = a.aPtr;
}
```

请注意，此方法中未使用 new 运算符，因此其作用域内未发生堆内存分配。

## 17.2.2 深拷贝

第二种拷贝构造函数称为深拷贝，也是大多数程序员为字符串类定义的类型。在这种拷贝构造函数中，原始对象的字符串副本会在堆内存中为新对象生成。深拷贝构造函数的内存管理工作与该类重载构造函数所做的工作非常相似。区别在于，程序代码引用了参数对象中维护的指向字符的字段，以便将字符串数据从参数对象的堆空间移动到为新实例化对象分配的堆空间。这种拷贝构造函数的完整方法定义如下。

```
Astring::Astring ( Astring& A )
{ if ( aPtr = new char [strlen(A.aPtr) + 1])
strcpy ( aPtr, A.aPtr );
else
{ cout << "Insufficient virtual memory" << endl;
exit (1);
}
}
```

顺便说一句，请注意，在默认构造函数、重载构造函数和拷贝构造函数的深拷贝版本中，new 运算符后面的 char 表达式都包含一个方括号表达式。

方括号表示法通常用于定义数组并括起来索引表达式以访问数组元素。同样，此语法告知我们，系统的内存管理器打算在程序的堆内存中分配一个字符数组，用于保存我们的字符串。当我们使用 delete 运算符从堆中释放为字符串分配的内存时，这一点很重要。此时，我们必须使用 delete [] 形式的 delete 运算符，以告诉内存管理器删除整个已分配的字符数组，而不仅仅是 delete 运算符引用的第一个字符位置。

## 17.2.3 测试 new 运算符返回的指针值

getPointerToString 方法访问指向字符的数据成员，以指示特定类对象最近使用 new 运算符是否成功分配了堆内存。其代码如下：

```
char* getPointerToString ()
{ return aPtr; }
```

对象中指针数据成员包含的值会返回给调用方，调用方必须在继续执行下一步之前将该值与 NULL 进行测试。请注意，getPointerToString 方法可用于提供一个调用方可以与 NULL 进行测试的指针值。此测试将指示 new 运算符无法为与新实例化对象关联的字符串获取堆内存。

## 17.2.4 更新字符串

updateString 方法在操作上与 getPointerToString 方法截然不同。updateString 方法必须替换与现有对象关联的字符串，并涉及获取和释放堆内存以及更新指针的所有相关复杂性。请注意，updateString 方法代表指定对象替换堆内存中现有的字符串。因此，对象的指向字符的数据成员中已经包含一个现有指针或引用。所以调用 getPointerToString 方法的测试是不够的，updateString 方法本身必须返回一个布尔值，以告知是否分配了新的堆内存。另一方面，getPointerToString 方法只需将指向字符的数据成员的内容返回给调用方，无论它包含 NULL 还是包含指向与类对象关联的堆内存中现有字符串的指针。调用程序可以按如下方式测试此返回值。

updateString 方法所做的工作与重载构造函数和深拷贝构造函数所做的工作相似，因为它必须为新字符串在堆内存中提供空间。但是，updateString 方法需要承担双重角色。当为对象提供新字符串时，updateString 方法必须释放包含先前与对象关联的字符串的堆内存，然后必须为新字符串获取新的堆内存。有时，新字符串比先前的字符串短或长度相同，但有时新字符串更长。这带来了一个战术问题，即平均大约一半的时间重用原始字符串的堆内存可能更经济。通常不这样做，因为这会导致编程复杂性。因此，在所有情况下，我们都会为新字符串获取堆内存，然后释放旧字符串占用的堆内存。此外，因为 updateString 方法是常规方法且能够向调用方返回值，我们将此方法声明为返回类型 bool，以便该方法可以向其调用方返回 true 或 false 的状态值。如果分配了堆内存，则将使用返回的状态值 true 将此信息传达给调用方，如下面的完整方法定义所示。如果返回 false，则新堆内存分配不成功。这些要求的编程在下面的 updateString 方法完整定义中显示。

```
bool updateString (char* X) // parameter indicates pointer to a null-
// terminated string which is not
// associated with an object of this class
{ bool status = false;
char* temp; // declare a temporary pointer variable to hold
// a pointer to a new string within this method
if ( temp = new char [strlen (X) + 1] ) // acquire new heap memory
```

