

```
// table.cpp:
#include "dc.h"
std::map<std::string,double> Table::table;
```

符号表是一个标准库 map。

文件 error.cpp 变为：

```
// error.cpp:
#include "dc.h"
// any more #includes or declarations
int Error::no_of_errors;
double Error::error(const string& s) { /* ... */ }
```

最后，文件 main.cpp 将如下所示：

```
// main.cpp:
#include "dc.h"
#include <sstream>
#include <iostream>
// redundant: in dc.h
void Driver::calculate() { /* ... */ }
int main(int argc, char* argv[]) { /* ... */ }
```

为了被识别为程序的*那个* main()，main() 必须是全局函数（§2.2.1，§15.4），因此这里不使用命名空间。

## 15.3.1 单头文件组织

系统的物理结构可以表示如下：

```
<sstream>
<map>
<string>
<cctype>
<iostream>
dc.h
table.cpp
parser.cpp
main.cpp
lexer.cpp
error.cpp
```

顶部的头文件都是标准库设施的头文件。对于许多形式的程序分析，可以忽略这些库，因为它们众所周知且稳定。对于小型程序，可以通过将所有 #include 指令移到公共头文件来简化结构。同样，对于一个小程序，将 error.cpp 和 table.cpp 从 main.cpp 中分离出来往往过于繁琐。

当程序较小且其各部分不打算单独使用时，这种单头文件风格的物理划分最有用。

注意，当使用命名空间时，程序的逻辑结构仍然在 dc.h 中体现。如果不使用命名空间，结构就会变得模糊，尽管注释会有所帮助。

对于较大的程序，在传统的基于文件的开发环境中，单头文件方法行不通。对公共头文件的更改会强制重新编译整个程序，而多个程序员对该单一头文件的更新容易出错。除非特别强调严重依赖命名空间和类的编程风格，否则随着程序增长，逻辑结构会退化。

## 15.3.2 多头文件组织

另一种物理组织方式让每个逻辑模块都有自己的头文件，定义它提供的设施。每个 .cpp 文件都有一个对应的 .h 文件，指定它提供的内容（其接口）。每个 .cpp 文件包含自己的 .h 文件，通常还包含其他 .h 文件，这些文件指定它为了实现接口中公布的服务需要从其他模块获得什么。这种物理组织对应于模块的逻辑组织。面向用户的接口放在其 .h 文件中，面向实现者的接口放在以 _impl.h 结尾的文件中，而模块的函数、变量等定义放在 .cpp 文件中。这样，解析器由三个文件表示。解析器的用户接口由 parser.h 提供：

```
// parser.h:

namespace Parser {
// interface for users

double expr(bool get);
}
```

实现解析器的函数 expr()、prim() 和 term() 的共享环境由 parser_impl.h 呈现：

```
// parser_impl.h:

#include "parser.h"
#include "error.h"
#include "lexer.h"

using Error::error;
using namespace Lexer;

namespace Parser {
// interface for implementers

double prim(bool get);
double term(bool get);
double expr(bool get);
}
```

如果我们使用 Parser_impl 命名空间（§14.3.3），用户接口与实现者接口之间的区别会更加清晰。

头文件 parser.h 中的用户接口被 #include，以便让编译器有机会检查一致性（§15.3.1）。

实现解析器的函数存储在 parser.cpp 中，同时包含 Parser 函数所需的头文件的 #include 指令：

```
// parser.cpp:
#include "parser_impl.h"
#include "table.h"
using Table::table;
double Parser::prim(bool get) { /* ... */ }
double Parser::term(bool get) { /* ... */ }
double Parser::expr(bool get) { /* ... */ }
```

用图形表示，解析器以及驱动程序对它的使用如下所示：

- parser.h
- lexer.h
- error.h
- table.h
- parser_impl.h
- main.cpp
- parser.cpp

正如预期，这与 §14.3.1 中描述的逻辑结构相当接近。为了简化此结构，我们本可以在 parser_impl.h 中而不是在 parser.cpp 中 #include table.h。然而，table.h 是一个例子，说明它对于表达解析器函数的共享上下文并非必要；它仅被其实现所需。事实上，它仅被一个函数 prim() 使用，因此如果我们真的热衷于最小化依赖，我们可以将 prim() 放在它自己的 .cpp 文件中，并且只在那里 `#include table.h`：

- parser.h
- lexer.h
- error.h
- table.h
- parser_impl.h
- parser.cpp
- prim.cpp

这种精细划分只适用于较大的模块。对于实际规模的模块，在个别函数需要时 #include 额外文件是常见的。此外，有多个 _impl.h 并不罕见，因为模块函数的不同子集需要不同的共享上下文。

请注意，_impl.h 记法既不是标准，甚至也不是常见约定；它只是我喜欢的命名方式。

为什么要费心使用这种更复杂的多头文件方案？显然，简单地将每个声明都扔进一个头文件（就像对 dc.h 所做的那样）需要少得多的思考。

多头文件组织可以扩展到比我们玩具解析器大几个数量级的模块，以及比我们计算器大几个数量级的程序。使用这种组织方式的根本原因是它提供了更好的关注点局部化。在分析大型程序时，程序员必须专注于相对小的一段代码。多头文件组织使得准确确定解析器代码依赖什么并忽略程序其余部分变得容易。单头文件方法迫使我们查看任何模块使用的每个声明，并决定它是否相关。简单的事实是，代码维护总是在信息不完整的情况下从局部视角进行的。多头文件组织使我们能够仅凭局部视角成功地“由内而外”工作。单头文件方法——就像其他每一种以全局信息库为中心的组织方式一样——需要自顶向下的方法，并将永远让我们疑惑究竟是什么依赖于什么。

更好的局部化导致编译模块所需的信息更少，从而编译更快。效果可能非常显著。我曾见过编译时间因简单的依赖分析而下降 1000 倍，从而更好地使用头文件。

### 15.3.2.1 计算器的其他模块

其余计算器模块可以类似地组织，就像解析器一样。然而，这些模块非常小，不需要它们自己的 _impl.h 文件。只有在逻辑模块的实现由许多需要共享上下文（除了提供给用户的内容之外）的函数组成时，才需要此类文件。

错误处理程序在 error.h 中提供其接口：

```
// error.h:
#include <string>
namespace Error {
int Error::number_of_errors;
double Error::error(const std::string&);
}
```

实现位于 error.cpp 中：

```
// error.cpp:
#include "error.h"
int Error::number_of_errors;
double Error::error(const std::string&) { /* ... */ }
```

词法分析器提供了一个相当大且杂乱的接口：

```
// lexer.h:
#include <string>
#include <iostream>
namespace Lexer {
enum class Kind : char {/* ... */};

class Token { /* ... */ };

class Token_stream { /* ... */ };

extern Token_stream is;

}
```

除了 lexer.h 之外，词法分析器的实现还依赖于 error.h 以及 <cctype> 中的字符分类函数（§36.2）：

```
// lexer.cpp:

#include "lexer.h"

#include "error.h"

#include <iostream>

// redundant: in lexer.h

#include <cctype>

Lexer::Token_stream is; // defaults to “read from cin”

Lexer::Token Lexer::Token_stream::get() { /* ... */ }

Lexer::Token& Lexer::Token_stream::current() { /* ... */ }
```

我们本可以将 error.h 的 #include 指令提取为 Lexer 的 _impl.h 文件。然而，我认为对于这个微小的程序来说这过于繁琐。

