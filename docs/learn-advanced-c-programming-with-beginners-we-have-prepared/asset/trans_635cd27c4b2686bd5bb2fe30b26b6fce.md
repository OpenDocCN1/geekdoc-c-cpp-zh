

用于写入二进制数据或更复杂场景的文件写入函数，如 fwrite。

## C 读取文件

在 C 中读取文件涉及使用文件相关函数从文件中检索数据。

- 文件指针：
  在 C 中读取文件数据时，使用文件指针（FILE*）。文件指针跟踪文件中的当前位置。

- 以读取模式打开文件：
  要从文件读取，通常将 "r" 模式与 fopen 函数一起使用。该模式以读取方式打开文件，如果文件不存在或打开时出错，则返回 NULL。

- 检查文件打开情况：
  在尝试从文件读取之前，检查文件是否成功打开至关重要。如果文件打开失败，fopen 函数返回 NULL。

- 读取文本数据：
  要从文件读取文本数据，通常使用 fscanf 或 fgets 等函数。fscanf 允许读取格式化数据，而 fgets 读取一行文本。

- 读取单个字符：
  fgetc 函数用于从文件读取单个字符。处理单个字符或小型数据时，此函数很有用。

- 读取格式化数据：
  如果文件中的数据是格式化的，通常使用 fscanf 函数。它允许使用类似于 printf 函数的格式字符串读取数据。

- 读取字符串：
  fgets 函数通常用于从文件读取字符串。它读取一行文本（包括空格），直到遇到换行符或达到指定的最大字符数。

- 读取二进制数据：
  要从文件读取二进制数据，将 "rb" 模式与 fopen 一起使用。二进制数据包括非文本信息，例如图像或序列化对象。

- 错误处理：
  在读取过程中检查错误至关重要。例如，文件可能不存在，或者可能存在文件权限问题。

- 处理文件结束（EOF）：
  从文件读取时，EOF（文件结束）标记表示没有更多数据可读。正确处理 EOF 至关重要，以避免无限循环。

- 关闭文件：
  从文件读取后，应使用 fclose 函数关闭文件。关闭文件对于释放与文件关联的系统资源很重要。

- 缓冲：
  C 中的文件 I/O 通常涉及缓冲，数据最初从内存缓冲区读取。了解缓冲对于优化读取操作至关重要。

- 在文件中定位：
  fseek 函数用于将文件指针移动到文件中的指定位置。这允许跳转到特定位置进行读取。

- 选择读取模式：
  读取模式（“r”用于读取或“rb”用于二进制读取）的选择取决于应用程序的具体要求。

- 文件描述符：
  在 C 中，文件 I/O 涉及使用文件描述符，即表示打开文件的整数。了解文件描述符对于低级文件操作至关重要。在 C 中读取文件是常见操作，尤其是当程序需要从外部源检索和处理数据时。正确处理文件打开、读取、错误检查和关闭对于健壮的文件 I/O 操作至关重要。

  在 C 中，以允许读取的模式打开文件后，使用 fscanf 或 fread 等函数从文件读取。下面是一个使用 fscanf 从文件读取内容的示例：

```c
#include <stdio.h>

int main() {
    // File pointer
    FILE *filePointer;

    // Open a file for reading ("r" mode)
    filePointer = fopen("example.txt", "r");

    // Check if the file was opened successfully
    if (filePointer == NULL) {
        printf("Unable to open the file for reading.\n");
        return 1; // Exit the program with an error code
    }

    // Read content from the file using fscanf
    char buffer[100]; // Buffer to store the read content

    // fscanf reads formatted data from the file, here reading a string
    while (fscanf(filePointer, "%99[^\n]", buffer) == 1) {
        // Display the read content
        printf("Read from file: %s\n", buffer);
    }

    // Close the file
    fclose(filePointer);

    return 0;
}
```

现在，让我们详细分析在 C 中从文件读取具体意味着什么：

### 以读取模式打开文件（fopen）：

fopen 函数用于打开文件。在此示例中，它以 "r" 模式打开，表示读取。

### 文件指针：

FILE *filePointer 声明指向文件结构的指针。fopen 函数返回指向 FILE 结构的指针，用于后续文件操作。

### 检查文件是否成功打开：

检查文件是否成功打开是良好做法。如果 fopen 无法打开文件，则返回 NULL。

### 从文件读取内容（fscanf）：

fscanf 函数用从文件读取格式化数据。在此示例中，它读取字符串直到遇到换行符（%99[^\n]），并将结果存储在缓冲区中。

### 显示读取的内容：

从文件读取的内容使用 printf 显示。

### 关闭文件（fclose）：

读取内容后，使用 fclose 关闭文件至关重要，以释放与文件关联的系统资源。

在 C 中从文件读取是常见操作，用于检索存储在文件中的数据。处理错误、检查文件是否成功打开以及适当关闭文件以避免资源泄漏至关重要。此外，您可以探索其他文件读取函数，如用于二进制数据或更复杂场景的 fread。

## C 结构体

在 C 中，结构体是用户定义的数据类型，允许您在单个名称下将不同类型的变量分组在一起。

- 定义：
  C 中的结构体是一种定义复合数据类型的方式，在单个名称下分组不同类型的变量。它允许您创建可容纳相关数据片段的记录或容器。

- 声明：
  使用 struct 关键字声明结构体，后跟标识结构体类型的名称。

  ```c
  Example: struct Student { int id; char name[50]; float gpa; };
  ```

- 成员：
  结构体内部的变量称为成员或字段。
  每个成员可以具有不同的数据类型。
  示例：在结构体 struct Student 中，id、name 和 gpa 是成员。

- 内存分配：
  结构体的内存是连续分配的，每个成员存储在结构体内的唯一偏移量处。

- 访问成员：
  结构体的成员使用点（.）运算符访问。
  示例：struct Student s; s.id = 101;

- 初始化结构体：
  结构体可以在声明时初始化，或稍后使用赋值运算符初始化。
  示例：struct Student s = {101, "John Doe", 3.8};

- 嵌套结构体：
  结构体可以嵌套在其他结构体中，允许创建复杂的数据结构。
  示例：struct Address { int streetNumber; char city[50]; }; struct Person { char name[50]; struct Address address; };

- 结构体数组：
  结构体数组允许存储多个相同类型的记录。
  示例：struct Student class[50];

- 结构体指针：
  指针可用于动态处理结构体。箭头（->）运算符用于通过指针访问成员。示例：struct Student *ptr = &s; ptr->id = 102;

- sizeof 运算符：
  sizeof 运算符用于查找结构体的大小（以字节为单位）。示例：int size = sizeof(struct Student);

- 将结构体传递给函数：
  结构体可以作为参数传递给函数，使函数能够处理结构化数据。
  示例：void display(struct Student s) { printf("ID: %d, Name: %s, GPA: %.2f", s.id, s.name, s.gpa); }

- typedef 关键字：
  typedef 关键字可用于为结构体创建别名，简化其使用。
  示例：typedef struct Student { int id; char name[50]; float gpa; } Student;

- 灵活数组成员（C99 及更高版本）：
  C99 及更高版本允许在结构体末尾使用灵活数组成员，从而实现动态大小。

