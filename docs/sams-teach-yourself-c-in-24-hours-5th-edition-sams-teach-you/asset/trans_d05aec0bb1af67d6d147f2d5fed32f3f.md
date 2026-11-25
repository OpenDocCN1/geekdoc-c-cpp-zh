

嵌入文件。你还希望为 PostMaster 发布一个 API，以便其他提供商可以规划未来与 PostMaster 协作。

你的 PostMasterMessage 类需要拥有一个设计良好的公共接口，而转换函数将是 PostMaster API 的主要组成部分。清单 22.2 展示了 PostMasterMessage 接口目前的样子。

> 由于此清单未定义基类（MailMessage），因此无法编译。

## 清单 22.2 PostMasterMessage.cpp 的完整文本

```
1: class PostMasterMessage : public MailMessage
2: {
3: public:
4: PostMasterMessage();
5: PostMasterMessage(
6: pAddress sender,
7: pAddress recipient,
8: pString subject,
9: pDate creationDate);
10:
11: // other constructors here
12: // remember to include copy constructor
13: // as well as constructor from storage
14: // and constructor from wire format
15: // Also include constructors from other formats
16:
17: pAddress& getSender() const;
18: pAddress& getRecipient() const;
19: void setSender(pAddress&);
20: // other member accessors
21: // operator functions here, including operator equals
22: // to turn messages of other formats into PostMaster messages
23:
24: private:
25: pAddress sender;
26: pAddress recipient;
27: pString subject;
28: pDate creationDate;
29: pDate lastModDate;
30: pDate firstReadDate;
31: pDate lastReadDate;
32: };
```

PostMasterMessage 类被声明为从 MailMessage 派生。将提供多个构造函数，以便从其他类型的邮件消息创建 PostMasterMessages。

预计将提供多个访问器，用于读取和设置各种成员数据，以及用于将消息的全部或部分转换为其他消息格式的访问器。你预计将这些消息存储到磁盘并从网络读取，因此也为这些目的标注了访问器。

## 在大型团队中编程

即使是这种初步架构，也足以表明各个开发团队应如何进行。通信团队可以着手开展通信后端工作，并与消息格式团队协商一个窄接口。

消息格式团队可能会像之前开始的那样，制定消息类的通用接口，然后将注意力转向如何将数据写入磁盘并读回的问题。在磁盘接口被充分理解后，该团队将处于有利位置，协商与通信层的接口。

消息编辑器可能会诱惑人们创建对消息类内部结构了如指掌的编辑器，但这将是一个糟糕的设计错误。他们同样必须与消息类协商一个非常窄的接口；消息编辑器对象应对消息的内部结构知之甚少。

## 持续的设计考量

随着项目的推进，你将反复面临这个基本设计问题：应该将某组功能（或信息）放在哪个类中？是应该由消息类拥有这个函数，还是由地址类拥有？是应该由编辑器存储这些信息，还是由消息自身存储？

你的类应按需知晓的原则运作，就像特工一样。它们不应分享比绝对必要更多的知识。

随着程序的推进，你将面临数百个设计问题。这些问题将从更宏观的“我们希望它做什么？”到更具体的“我们如何让它运行？”

虽然你的实现细节在发布代码之前不会最终确定，并且在工作过程中某些接口将继续转移和变化，但你必须确保在过程早期就充分理解设计。在编写代码之前，你必须清楚自己正在构建什么，这一点至关重要。软件夭折的最常见原因，必定是在过程早期，对正在构建的东西缺乏足够的共识。

为了了解设计过程是怎样的，请审视这个问题：菜单上会有什么？对于 PostMaster，第一个选项很可能是“新建邮件消息”，这立即引出了另一个设计问题：当用户选择“新建邮件消息”时会发生什么？是先创建编辑器，然后由编辑器创建邮件消息，还是先创建新邮件消息，然后由消息创建编辑器？

你正在处理的命令是“新建邮件消息”，因此创建新邮件消息似乎是显而易见的做法。但是，如果用户在开始编写消息后点击取消，会发生什么呢？也许更干净的做法是先创建编辑器，并让它创建（并拥有）新消息。

这种方法的问题是，编辑器在创建消息时需要以不同于编辑消息的方式行事；而如果先创建消息，然后将其交给编辑器，则只需要一组代码，因为一切都是对现有消息的编辑。

如果先创建消息，由谁来创建？是由菜单命令代码创建的吗？如果是这样，菜单是否也告诉消息自行编辑，还是这是消息构造函数的一部分？

乍一看，让构造函数来做这件事似乎很合理；毕竟，每次创建消息时，你可能都想编辑它。尽管如此，这并不是一个好的设计思路。首先，前提可能是错误的：你可能会创建“预制”消息（即发送给系统操作员的错误消息），这些消息不会放入编辑器。其次，更重要的是，构造函数的工作是创建对象；它不应多做也不应少做。邮件消息创建后，构造函数的工作就完成了。添加对编辑函数的调用只会混淆构造函数的角色，并使邮件消息容易受到编辑器故障的影响。

更糟糕的是，编辑函数将调用另一个类——编辑器——从而导致其构造函数被调用。但编辑器既不是消息的基类，也不包含在消息中。如果消息的构建依赖于编辑器的成功构建，那将是不幸的。

最后，如果消息无法成功创建，你根本不想调用编辑器；然而，在这种情况下，成功创建却依赖于调用编辑器！显然，你希望在调用 Message::Edit() 之前，先完全从消息的构造函数中返回。

## 使用驱动程序

在过程中尽早暴露设计问题的一种方法是创建驱动程序。驱动程序是仅用于演示或测试其他函数的函数。例如，PostMaster 的驱动程序可能提供一个简单的菜单，用于创建 PostMasterMessage 对象、操作它们，并以其他方式测试部分设计。这也被称为测试框架。

清单 22.3 展示了 PostMasterMessage 类的一个更健壮的定义以及一个简单的驱动程序。

## 清单 22.3 Driver.cpp 的完整文本

```
1: #include <iostream>
2: #include <string>
3:
4: typedef unsigned long pDate;
5:
6: enum SERVICE { PostMaster, Interchange,
7: Gmail, Hotmail, AOL, Internet };
8:
9: class String
10: {
11: public:
12: // constructors
13: String();
14: String(const char * const);
15: String(const String&);
16: ~String();
17:
18: // overloaded operators
19: char& operator[](int offset);
20: char operator[](int offset) const;
21: String operator+(const String&);
22: void operator+=(const String&);
23: String& operator=(const String&);
24: friend std::ostream& operator<<
25: (std::ostream& stream, String& newString);
26: // General accessors
27: int getLen() const { return len; }
28: const char * getString() const { return string; }
29: static int constructorCount;
30:
31: private:
32: String(int); // private constructor
33: char * string;
34: int len;
35: };
36:
37: // default constructor creates string of 0 bytes
38: String::String()
39: {
40: string = new char[1];
41: string[0] = '\0';
42: len = 0;
43: // std::cout << "\tDefault string constructor\n";
44: // constructorCount++;
45: }
46:
47: // private (helper) constructor, used only by
48: // class functions for creating a new string of
49: // required size. Null filled.
