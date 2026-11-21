
缺乏简化并行for循环迭代的语言特性会让具有传统计算背景的人感到沮丧。并行Java有做到这一点的最简洁方式。另一方面，此次调查非常狭窄地聚焦于基于for循环的数值计算。读者可能会认为其他方法中的某一种更适合其他类型的并发。

这里有一个关键教训。鉴于Java开发者可用的并发技术多种多样，开发者应该对其应用程序进行插桩，并比较并行化和非并行化版本的应用程序，以确保获得预期的行为。

此页故意留空。

## 4 Java调用原生代码

在混合使用Java和C时，设计师最可能会使用C进行“数值运算”以及执行需要低执行抖动的任务。Java可能会用于执行其他任务，例如日志记录、外部应用程序通信、节点间协调和数据持久化。创建了基准测试以更好地了解如何从Java最快地调用C，并评估各选项的相对难度。此处主要关注数组中的数值数据。本研究不尝试调查结构体或字符串的使用，尽管此处调查的大多数替代方案都支持这些。

Java提供了一个低级API，用于从Java调用C以及反之亦然。这就是Java本地接口（JNI）。直接使用JNI可能会很麻烦，因为访问数组参数可能需要多次JNI服务调用。但是，整数参数是直接传递的。

如果从C API开始，就必须修改方法签名以接受来自Java的直接调用。通常更简单的做法是编写一个代理，它接受Java调用，锁定任何Java数组（以便垃圾回收器不会移动数据），在需要时复制数组，然后调用实际的C函数。当C函数返回时，修改后的数组必须写回并解锁。

这是访问Java数据的最快方式，尽管很笨拙。JNI代理代码是必须针对目标机器和操作系统编译和链接的C代码。因此，通过JNI的调用不是平台无关的。

对于Java到C的调用，有更高级别的选项。大多数都有平台依赖性，尽管有一个选项针对一组重要的流行操作系统和目标硬件实现了平台无关性。

更高级别的选项通常隐藏JNI细节，并力求提供简单的Java接口和简单的C接口。它们通常作为开发者编译时操作静态构建本地代理类，或者通过即时构建“胶水”动态构建。四个这样的选项是Java Native Access（JNA）、BridJ、Simplified Wrapper and Interface Generator（SWIG）和HawtJNI。

来自JNA仓库站点的描述：

> “JNA使Java程序能够轻松访问本地共享库（Windows上的DLL），而无需编写除Java代码以外的任何内容——不需要JNI或本地代码。[...] 访问在运行时动态进行，无需代码生成。[...] Java调用看起来就像在本地代码中一样。[...] JNA库使用一个小的本地库存根来动态调用本地代码。开发者使用Java接口来描述目标本地库中的函数和结构体。[...] 虽然在某种程度上关注性能，但正确性和易用性优先。”

Bridj是一个库，它：

35 “Java Native Interface规范。” Oracle Java SE Documentation. <http://docs.oracle.com/javase/7/docs/technotes/guides/jni/spec/jniTOC.html> 36 “Java Native Access (JNA).” <https://github.com/twall/jna#readme> 37 “Bridj：让Java和Scala调用C、C++、Objective-C、C#...” <http://code.google.com/p/bridj/>

> "让你能够从Java调用C、C++和Objective-C库，就像在编写本地代码一样。它是JNA的一个较新替代方案。借助[工具]JNAeractor³⁸，它为C/C++代码提供清晰且无歧义的映射，以及用于操作指针、类、结构体、联合体等的非常直接且强类型的API。..."

使用JNAeractor，可以生成一个Java .jar文件，其中包含所有必要的预构建胶水逻辑，并可以将本地库内置其中，以便极其易于使用。使用Bridj，可以使用Java代码在本地内存中分配结构体，从而无需将Java数据转换为C数据及其相关开销。此外，Bridj会创建代理Java对象，当Java对象被回收时，这些对象会清理C端数据。因此，Bridj允许开发者利用Java垃圾回收器来保持C数据也得到正确的垃圾回收。JNAeractor生成的代码是纯Java代码，这意味着生成的Java代理类将在Bridj已运行的任何目标机器和操作系统上运行。

### SWIG³⁰:

> "是一种软件开发工具，用于连接用C和C++编写的程序与各种高级编程语言。SWIG用于不同类型的目标语言，包括常见的脚本语言，如Perl、PHP、Python、Tcl和Ruby[和Java]……SWIG通常用于解析C/C++接口，并生成上述目标语言调用C/C++代码所需的“胶水代码”。"

要生成此胶水代码，要求开发者编写一个SWIG特定的接口文件，以识别各种结构映射选项并识别要暴露的API。SWIG生成代理Java和C代码。C代码必须针对目标机器和操作系统进行编译和链接。

### 最后，HawtJNI⁴⁰:

> "HawtJNI是一个代码生成器，用于生成实现Java本地方法所需的JNI代码。它基于jnigen代码生成器，该生成器是SWT Tools项目的一部分，用于生成为Eclipse平台提供动力的所有JNI代码。"

HawtJNI允许开发者编写一个与目标C方法匹配的Java源类，并生成所需的JNI代理代码。对于喜欢Maven的人来说，它与Maven集成良好。

## 4.1 为Java到C调用生成桥接代码

每个桥接工具/库都有自己创建到C的桥接代码的方式。对于此处执行的实验，目标C代码显示在清单4-1和清单4-2中。为清晰起见，代码分两个清单显示。

### 清单4-1. 带整数参数的C测试方法

```
int sfInt1 (int i1){
    return i1;
}

int sfInt2 (int i1, int i2){
    return i1;
}

int sfInt5 (int i1, int i2, int i3, int i4, int i5){
    return i1;
}

int sfInt10 (int i1, int i2, int i3, int i4, int i5, int i6, int i7, int i8, int i9, int i10){
    return i1;
}
```

### 清单4-2. 带数组参数的C测试方法

```
// Access one value from the array
double saDouble1(const double a1[]){
    return a1[0];
}

// Access one value from one array. Ignore the second array
double saDouble2 (const double a1[], const double a2[], int n){
    return a1[0];
}

// Modify the contents of the second array, by copying from the first array
double saDouble2rw (const double a1[], double a2[], int n){
    for (i = 0; i<n; i++){
        a2[i] = a1[i];
    }
    return a1[0];
}
```

### 4.1.1 Java本地接口

JNI API和规范42是Java标准版文档的一部分。要直接使用JNI，开发者必须：

- 按照JNI约定重写目标方法签名，或
- 编写一个遵循JNI约定并调用所需C API的C代理类。

然后，此C代码被编译、链接，并作为特定于平台的本地库分发。

此处执行的测试的JNI代码显示在清单4-3和清单4-4中。JNI为所有方法调用添加两个参数，即JNIEnv和jclass参数。这些参数允许C代码回调到Java，以访问Java端的元数据和数据。

42 "Java Native Interface规范." Oracle Java SE Documentation, <http://docs.oracle.com/javase/7/docs/technotes/guides/jni/spec/jniTOC.html>
