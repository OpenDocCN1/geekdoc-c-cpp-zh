

## 创建 BinaryReader 对象的基本语法

```
gcnew BinaryReader(stream)
```

## BinaryReader 类的常用方法

| 方法 | 描述 |
| :--- | :--- |
| PeekChar() | 在不移动到下一个位置的情况下，返回输入流中下一个可用的字符。如果没有更多字符可用，此方法返回 -1。 |
| Read() | 从输入流中返回下一个可用的字符，并移动到文件中的下一个位置。 |
| ReadBoolean() | 从输入流中返回一个布尔值，并将流的当前位置前移一个字节。 |
| ReadByte() | 从输入流中返回一个字节，并相应地移动流的当前位置。 |
| ReadChar() | 从输入流中返回一个字符，并相应地移动流的当前位置。 |
| ReadDouble() | 从输入流中返回一个双精度浮点数值，并将流的当前位置前移 8 个字节。 |
| ReadInt32() | 从输入流中返回一个 4 字节有符号整数，并将流的当前位置前移 4 个字节。 |
| ReadString() | 从输入流中返回一个字符串，并将流的当前位置前移字符串中的字符数。 |
| Close() | 关闭 BinaryReader 对象及其关联的 FileStream 对象。 |

## 将二进制文件中的数据读入 Product 对象集合的代码

```
BinaryReader^ binaryIn =
    gcnew BinaryReader(
    gcnew FileStream(path, FileMode::OpenOrCreate, FileAccess::Read));

List<Product^>^ products = gcnew List<Product^>();
while (binaryIn->PeekChar() != -1)
{
    Product^ product = gcnew Product();
    product->Code = binaryIn->ReadString();
    product->Description = binaryIn->ReadString();
    product->Price = binaryIn->ReadDouble();
    products->Add(product);
}

binaryIn->Close();
```

## 描述

- 使用 BinaryReader 对象可以从二进制文件中读取单个字符或整个字段。要读取单个字符，请使用 Read 方法。要读取字段，请使用指示字段包含的数据类型的方法。
- 可以使用 PeekChar 方法来确定输入流是否位于流的末尾。

## 使用二进制文件的类

图 17-10 展示了 ProductDB 类的代码，您在图 17-7 中见过该类，但这次它使用二进制文件而不是文本文件。由于此类中的方法与文本文件的方法相似，您应该不难理解它们的工作原理。
但是请注意，此类中两个方法的签名与图 17-7 中 ProductDB 类的方法签名相同。因此，这两个类都可以与第 12 章中介绍的产品维护应用程序一起使用。这清楚地说明了封装的好处：调用方法不知道也不关心方法是如何实现的。因此，程序员可以更改这些方法的实现方式，而无需更改应用程序的其余部分。

## 使用二进制文件的类

```
using namespace System;
using namespace System::IO;
using namespace System::Collections::Generic;

public ref class ProductDB
{
	private: static String^ dir = L"C:\\C++ 2008\\Files\\";
	private: static String^ path = dir + L"Products.dat";

	public: static List<Product^>^ GetProducts()
	{
		if (!Directory::Exists(dir))
			Directory::CreateDirectory(dir);

		BinaryReader^ binaryIn =
		gcnew BinaryReader(
		gcnew FileStream(path, FileMode::OpenOrCreate, FileAccess::Read));

		List<Product^>^ products = gcnew List<Product^>();
		while (binaryIn->PeekChar() != -1)
		{
			Product^ product = gcnew Product();
			product->Code = binaryIn->ReadString();
			product->Description = binaryIn->ReadString();
			product->Price = binaryIn->ReadDouble();
			products->Add(product);
		}
		binaryIn->Close();

		return products;
	}

	public: static void SaveProducts(List<Product^>^ products)
	{
		BinaryWriter^ binaryOut =
		gcnew BinaryWriter(
		gcnew FileStream(path, FileMode::Create, FileAccess::Write));

		for each (Product^ product in products)
		{
			binaryOut->Write(product->Code);
			binaryOut->Write(product->Description);
			binaryOut->Write(product->Price);
		}
		binaryOut->Close();
	}
}
```

## 透视

在本章中，您学习了如何读取和写入文本文件和二进制文件中的数据。当您需要一种相对简单的方法来存储有限数量的记录（每条记录包含有限数量的字段）时，可以使用这些文件。但是，当应用程序的数据要求更复杂时，通常使用数据库而不是文本文件或二进制文件更合理。

## 术语

- 输入文件
- 输出文件
- I/O 操作
- 文件 I/O
- 文本文件
- 字段
- 记录
- 二进制文件
- 流
- 输出流
- 输入流
- 文本流
- 二进制流

## 练习 17-1 使用文本文件

- 1. 打开 C:\C++ 2008\Chapter 17\CustomerText 目录中的项目。这是您为练习 12-1 开发的客户维护应用程序，但它不保存或检索数据。
- 2. 在 CustomerDB 类中，向 GetCustomers 和 SaveCustomers 方法添加代码，使它们使用文本文件来读取和写入 List<Customer^> 对象。除非您在下载并安装本书文件后移动了该文件，否则该文件的路径应为 C:\C++ 2008\Files\Customers.txt。然后，向两个窗体中的方法添加代码，使它们使用 CustomerDB 类来读取和写入文本文件。
- 3. 通过添加和删除客户来测试应用程序。要验证数据是否已保存到磁盘，请停止应用程序并再次运行它。或者，在测试运行后，使用记事本等文本编辑器打开该文件。

## 练习 17-2 使用二进制文件

- 1. 使用 Windows 资源管理器复制您为上一个练习在 Chapter 17 目录中创建的名为 CustomerText 的目录。然后，将该目录重命名为 CustomerBinary，并打开该目录中的项目。
- 2. 修改 CustomerDB 类，使其使用名为 Customers.dat 的二进制文件而不是文本文件。此外，保持 GetCustomers 和 SaveCustomers 方法的签名不变，因此您不需要修改调用这些方法的窗体类中的代码。然后，通过添加和删除客户来测试应用程序。

## 如何使用 XML 文件

XML 是一种存储数据的标准方式。虽然 XML 常用于在应用程序之间交换数据（尤其是基于 Web 的应用程序），但也可以用于在文件中存储结构化数据。在本章中，您将学习创建 XML 文档的基础知识，并学习如何将这些文档存储在文件中。

- **XML 简介** .................... 500
  - XML 文档 ........................... 500
  - XML 标记、声明和注释 ......... 502
  - XML 元素 .............................. 502
  - XML 属性 ............................ 504
- **如何使用 XML 编辑器** ............ 506
  - 如何创建新的 XML 文件 ................ 506
  - 如何打开现有的 XML 文件 ............. 506
  - 如何编辑 XML 文件 ..................... 506
- **如何使用 XML** ...................... 508
  - 如何使用 XmlWriter 类 .............. 508
  - 编写 XML 文档的代码 ............ 510
  - 如何使用 XmlReader 类 .............. 512
  - XmlReader 类如何读取节点 ......... 514
  - 读取 XML 文档的代码 ............. 516
  - 使用 XML 文件的类 ........... 516
- **透视** ............................. 520

## XML 简介

本主题向您介绍 XML 的基础知识。在此，您将了解 XML 是什么、如何使用它，以及创建简单 XML 文档必须遵循的规则。

## XML 文档

XML（可扩展标记语言）是一种使用标记来标识每个数据元素以结构化数据的标准方式。在某些方面，XML 类似于 HTML，HTML 是用于格式化万维网上 HTML 文档的标记语言。因此，如果您熟悉 HTML，那么学习如何创建 XML 文档将毫无困难。

图 18-1 显示了一个包含三个产品数据的简单 XML 文档。每个产品都有代码、描述和价格。在接下来的两个图中，您将了解此 XML 文档中标记的工作原理。但是，即使不了解这些细节，您也可以从此 XML 文档表示的三个产品中识别出代码、描述和价格。

XML 最初设计用于结构化通过万维网发送的数据。但是，使用 .NET 开发 Web 应用程序时，您不需要直接处理 XML。相反，.NET Framework 类会为您处理 XML 细节。除了用于 Web 应用程序之外，XML 还在 .NET Framework 内部用于存储数据以及在 Framework 的各种组件之间交换数据。

您还可以将 XML 文件用作第 17 章中描述的文本文件和二进制文件的替代方案。例如，在本章后面，您将学习如何为产品维护应用程序创建一个使用 XML 文件的 ProductDB 类。

