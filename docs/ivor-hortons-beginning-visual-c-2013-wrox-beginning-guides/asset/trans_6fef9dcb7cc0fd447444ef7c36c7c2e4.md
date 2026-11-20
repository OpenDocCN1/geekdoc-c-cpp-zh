

```
catch( const char* pEx)
{
    cerr << pEx << endl;
    cerr << "Ending program." << endl;
    return 1;
}
```

## 函数的工作原理

在 main() 中，你设置了 char 数组 buffer，用于接受最多 80 个字符长的表达式（包括字符串终止符）。表达式在无限 for 循环中使用 getline() 函数读取。获取输入后，通过调用 eatspaces() 从字符串中删除空格。

main() 提供的所有其他功能也都在循环中。它检查空字符串，即仅由空字符 '\0' 组成的字符串，在这种情况下程序结束。它还输出 expr() 函数返回的值。执行此操作的语句位于 try 块中，因为 expr() 及其间接调用的 number() 函数在出错时都可能抛出异常。两个函数抛出的异常类型相同。catch 块将捕获 const char* 类型的异常，因此它将捕获任一函数抛出的异常。当抛出异常时，catch 块输出作为异常的字符串并结束程序。

将所有函数定义添加到代码中并编译运行后，你应该得到类似于以下的输出：

```
2 * 35
= 70

2/3 + 3/4 + 4/5 + 5/6 + 6/7
= 3.90714

1 + 2.5 = 2.5*2.5 + 2.5*2.5*2.5
= 25.375
```

你可以输入任意多个计算，当你不想继续时，只需按 Enter 结束程序。如果想查看错误处理的实际效果，只需输入一个无效表达式。

## 扩展程序

现在你已经有了一个可用的计算器，可以开始考虑如何扩展它。能够处理表达式中的括号不是很好吗？这难道不困难，是吗？让我们试一试。

思考一下表达式中可能出现的括号内内容与你迄今所做的表达式分析之间的关系。看看你想要处理的那种表达式示例：

```
2*(3 + 4) / 6 - (5 + 6) / (7 + 8)
```

请注意，括号之间的表达式在我们原来的术语中始终构成一个项的一部分。无论你想出什么样的计算，这始终成立。事实上，如果你能将括号内表达式的值代回原始字符串，你就会得到一个已经可以处理的东西。这表明了一种处理括号的可能方法。你可能可以将括号中的表达式视为另一个数字，并修改 number() 函数来解析括号中出现的任何内容的值。

这听起来是个好主意，但“解析”括号中的表达式需要一些思考：成功的关键在于这里使用的术语。出现在括号内的表达式是一个完整表达式的绝佳示例，而你已经拥有 expr() 函数，它将返回表达式的值。如果你能让 number() 函数解析括号内的内容并从字符串中提取出来，你可以将子字符串传递给 expr() 函数，递归将真正简化问题。此外，你不需要担心嵌套括号。任何一组括号都包含你定义的表达式，因此嵌套括号会自动得到处理。递归再次获胜。

让我们尝试重写 number() 以识别括号中的表达式：

```cpp
// Function to recognize an expression in parentheses
// or a number in a string
double number(const char* str, size_t& index)
{
    double value{}; // Store the resulting value
    if(*(str + index) == '(') // Start of parentheses
    {
        char* pbstrt{};
        pbstrt = extract(str, ++index); // Pointer for substring
        value = expr(pbstrt); // Extract substring in brackets
        delete[]pbstrt; // Get the value of the substring
        return value; // Clean up the free store
    }
    // Return substring value
    // There must be at least one digit...
    if(!isdigit(*(str + index)))
    {
        // There's no digits so input is junk...
        char message[51] {"Invalid character in number: "};
        strncat(message, str+index, 1); // Append the character
        throw message;
    }
    while(isdigit(*(str + index))) // Loop accumulating leading digits
        value = 10*value + (*(str + index++) - '0');
    if(*(str + index) == '.') // Not a digit when we get to here
        return value; // so check for decimal point
        // and if not, return value
    double factor{1.0}; // Factor for decimal places
    while(isdigit(*(str + ++index))) // Loop as long as we have digits
    {
        factor *= 0.1; // Decrease factor by factor of 10
        value = value + (*(str + index) - '0')*factor; // Add decimal place
    }
    return value; // On loop exit we are done
}
```

这还不完整，因为你仍然需要 `extract()` 函数，但你稍后会修复它。

## 函数的工作原理

为了支持括号，几乎没有做什么改动。我猜这有点作弊，因为你使用了尚未编写的 `extract()` 函数，但只需一个额外的函数，你就可以获得任意多层的嵌套括号。这真是锦上添花，全靠递归的魔力！

`number()` 现在做的第一件事是测试左括号。如果找到一个，它会调用另一个函数 `extract()` 来从原始字符串中提取括号之间的子字符串。这个新子字符串的地址存储在指针 `psubstr` 中，因此你通过将此指针作为参数传递来对子字符串应用 `expr()`。结果存储在 `value` 中，并在释放 `extract()` 函数中在自由存储区分配的内存后（正如你最终将实现的那样），你将子字符串获得的值作为普通数字返回。当然，如果一开始就没有左括号，函数 `number()` 将完全像以前一样继续。

## 提取子字符串

你现在需要编写 `extract()` 函数。它并不困难，但也并非易事。主要的复杂性来自这样一个事实：括号内的表达式也可能包含其他括号组，因此你找到左括号后，不能只是去查找第一个右括号。你还必须留意更多的左括号，并且对于找到的每一个左括号，忽略对应的右括号。你可以通过在过程中维护左括号计数来实现这一点，每找到一个左括号就将计数加一。如果左括号计数不为零，你找到的每个右括号就将计数减一；如果左括号计数为零且找到一个右括号，则你到达了子字符串的末尾。提取带括号子字符串的机制如图 6-8 所示。

![](img/a15a882028969bf2beb78a417e3d0eec_300_0.png)

因为你在此处提取的字符串包含括号之间的子表达式，最终 extract() 将再次被调用来处理它们。

extract() 函数还需要为子字符串分配内存并返回指向它的指针。当然，原始字符串中当前位置的索引最终必须选择子字符串之后的字符，因此该参数应指定为引用。因此 extract() 的原型是：

```cpp
char* extract(const char* str, size_t& index); //Function to extract a substring
```

你现在可以尝试定义该函数：

```cpp
// Function to extract a substring between parentheses
// (requires cstring header file)
char* extract(const char* str, size_t& index)
{
    char* ptr{}; // Pointer to new string for return
    size_t numl{}; // Count of left parentheses found
    size_t bufindex{index}; // Save starting value for index

    do
    {
        switch(*(str + index))
        {
        case ')': // Reduce count of '(' to be matched
            if(0 == numl)
            {
                ++index;
                ptr = new char[index - bufindex];
                if(!ptr)
                {
                    throw "Memory allocation failed.";
                }
                // Copy substring to new memory
                strncpy_s(ptr, str+bufindex, str+bufindex, index-bufindex-1);
                return ptr; // Return substring in new memory
            }
            else
            {
                numl--; // Reduce count of '(' to be matched
                break;
            }
        case '(': // Increase count of '(' to be
            numl++; // matched
            break;
        } while(*(str + index++) != '\0'); // Loop - don't overrun end of string
    throw "Ran off the end of the expression, must be bad input.";
}
```

