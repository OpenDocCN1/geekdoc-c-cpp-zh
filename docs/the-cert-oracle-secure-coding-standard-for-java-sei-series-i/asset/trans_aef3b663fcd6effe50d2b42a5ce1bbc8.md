

```
dataArray = new char[10];
// Initialize
}

public CharBuffer getBufferCopy() {
CharBuffer cb = CharBuffer.allocate(dataArray.length);
cb.put(dataArray);
return cb;
}
}
```

## 不符合规范的代码示例 (duplicate())

此不符合规范的代码示例调用 `duplicate()` 方法来创建并返回 `CharBuffer` 的副本。如 `duplicate()` 方法的契约所述，返回的缓冲区与原始缓冲区共享同一个数组。因此，如果调用方修改了底层数组的元素，这些修改也会影响原始缓冲区。

```
final class Dup {
CharBuffer cb;
public Dup() {
cb = CharBuffer.allocate(10);
} // Initialize

public CharBuffer getBufferCopy() {
return cb.duplicate();
}
}
```

## 符合规范的解决方案 (asReadOnlyBuffer())

此符合规范的解决方案向不可信代码暴露 `CharBuffer` 的只读视图。

```
final class Dup {
CharBuffer cb;
public Dup() {
cb = CharBuffer.allocate(10);
}
// Initialize
public CharBuffer getBufferCopy() {
    return cb.asReadOnlyBuffer();
}
}
```

## 风险评估

使用 `wrap()` 或 `duplicate()` 方法创建的缓冲区若被暴露，可能允许不可信的调用方修改原始数据的内容。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| FIO05-J | 中等 | 可能 | 低 | P18 | L1 |

自动检测 对此漏洞进行可靠的自动检测不可行。启发式方法可能有用。

## 参考文献

- [API 2006] 类 CharBuffer
- [Hitchens 2002] 2.3 复制缓冲区

## FIO06-J. 不要在单个 InputStream 上创建多个缓冲包装器

Java 输入类（如 `Scanner` 和 `BufferedInputStream`）通过缓冲底层输入流来实现快速、非阻塞 I/O。程序可以在 `InputStream` 上创建多个包装器。然而，围绕单个输入流使用多个包装器的程序，其行为可能取决于包装器是否允许前瞻，从而表现出不可预测性。攻击者可以利用这种行为差异，例如重定向 `System.in`（来自文件）或使用 `System.setIn()` 方法重定向 `System.in`。一般来说，任何支持非阻塞缓冲 I/O 的输入流都易受这种误用的影响。

输入流不得拥有多个缓冲包装器。相反，每个输入流应创建并仅使用一个包装器，可以将其作为参数传递给需要它的方法，或将其声明为类变量。

## 不符合规范的代码示例

此不符合规范的代码示例在 `System.in` 上创建了多个 `BufferedInputStream` 包装器，尽管只有一个 `BufferedInputStream` 的声明。`getChar()` 方法在每次调用时都会创建一个新的 `BufferedInputStream`。在一次调用期间从底层流读取并放入缓冲区的数据，无法放回底层流以供第二次调用访问。因此，`getChar()` 某次执行结束时缓冲区中剩余的数据将丢失。虽然此不符合规范的代码示例使用的是 `BufferedInputStream`，但任何缓冲包装器都是不安全的；例如，使用 `Scanner` 时也可利用此条件进行攻击。

```
public final class Inputlibrary {
    public static char getChar() throws EOFException, IOException {
        // wrapper
        BufferedInputStream in = new BufferedInputStream(System.in);
        int input = in.read();
        if (input == -1) {
            throw new EOFException();
        }
        // Down casting is permitted because InputStream
        // guarantees read() in range
        // 0..255 if it is not -1
        return (char) input;
    }

    public static void main(String[] args) {
        try {
            // Either redirect input from the console or use
            // System.setIn(new FileInputStream("input.dat"));
            System.out.print("Enter first initial: ");
            char first = getChar();
            System.out.println("Your first initial is " + first);
            System.out.print("Enter last initial: ");
            char last = getChar();
            System.out.println("Your last initial is " + last);
        } catch (EOFException e) {
            System.err.println("ERROR");
            // Forward to handler
        } catch (IOException e) {
            System.err.println("ERROR");
            // Forward to handler
        }
    }
}
```

## 实现细节 (POSIX)

在 Java 1.6.0 下编译并从命令行运行时，该程序能成功读取两个字符并将其打印出来。但是，当将文件重定向到标准输入时，程序会抛出 `EOFException`，因为第二次调用 `getChar()` 在遇到流结束时发现没有可读取的字符。

乍看之下，似乎可以使用 `BufferedInputStream` 的 `mark()` 和 `reset()` 方法来替换已读取的字节。然而，这些方法通过操作 `BufferedInputStream` 的内部缓冲区（而非直接操作底层流）来提供前瞻功能。由于示例代码在每次调用 `getChar()` 时都会创建一个新的 `BufferedInputStream`，因此之前的 `BufferedInputStream` 的内部缓冲区会丢失。

## 符合规范的解决方案 (类变量)

在 `System.in` 上创建并仅使用一个 `BufferedInputStream`。此符合规范的解决方案通过将其声明为类变量，确保所有方法都可以访问该 `BufferedInputStream`。

```
public final class Inputlibrary {
    private static BufferedInputStream in =
            new BufferedInputStream(System.in);

    public static char getChar() throws EOFException, IOException {
        int input = in.read();
        if (input == -1) {
            throw new EOFException();
        }

        in.skip(1); // This statement is to advance to the next line
        // The noncompliant code example deceptively
        // appeared to work without it (in some cases)
        return (char) input;
    }

    public static void main(String[] args) {
        try {
            System.out.print("Enter first initial: ");
            char first = getChar();
            System.out.println("Your first initial is " + first);
            System.out.print("Enter last initial: ");
            char last = getChar();
            System.out.println("Your last initial is " + last);
        } catch (EOFException e) {
            System.err.println("ERROR");
            // Forward to handler
        } catch (IOException e) {
            System.err.println("ERROR");
            // Forward to handler
        }
    }
}
```

## 实现细节 (POSIX)

在 Java 1.6.0 下编译并从命令行运行时，该程序能成功读取两个字符并将其打印出来。与不符合规范的代码示例不同，当将文件重定向到标准输入运行时，该程序也能产生正确的输出。

## 符合规范的解决方案 (可访问的类变量)

此符合规范的解决方案同时使用 `System.in` 和 `InputLibrary` 类，后者在 `System.in` 周围创建了一个缓冲包装器。由于 `InputLibrary` 类和程序的其余部分必须共享一个缓冲包装器，因此 `InputLibrary` 类必须导出对该包装器的引用。`InputLibrary` 类外部的代码必须使用导出的包装器，而不是在 `System.in` 周围创建并使用其自己的额外缓冲包装器。

```
public final class Inputlibrary {
    private static BufferedInputStream in =
        new BufferedInputStream(System.in);

    static BufferedInputStream getBufferedWrapper() {
        return in;
    }
}

// ...other methods
}

// Some code that requires user input from System.in
class AppCode {
    private static BufferedInputStream in;

    AppCode() {
        in = Inputlibrary.getBufferedWrapper();
    }

    // ...other methods
}
```

请注意，默认情况下从流读取不是线程安全的操作；因此，此符合规范的解决方案在多线程环境中可能不适用。在这种情况下，需要显式同步。

## 风险评估

在 `InputStream` 周围创建多个缓冲包装器，在重定向 `InputStream` 时可能导致程序行为出乎意料。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| FIO06-J | 低 | 不太可能 | 中等 | P2 | L3 |

自动检测 在一般情况下，对此漏洞进行可靠的自动检测不可行。启发式方法可能有用。

## 参考文献

- [API 2006] 方法 read
- [API 2006] 类 BufferedInputStream

## FIO07-J. 不要让外部进程在输入和输出流上阻塞

`java.lang.Runtime` 类的 `exec()` 方法及相关的 `ProcessBuilder.start()` 方法可用于调用外部程序。在运行期间，这些程序由 `java.lang.Process` 对象表示。该进程包含一个输入流、一个输出流和一个错误流。由于 `Process` 对象允许 Java 程序与其外部进程通信，因此该进程的输入流是一个 `OutputStream` 对象，可通过 `Process.getOutputStream()` 方法访问。同样，该进程的输出流和错误流均由 `InputStream` 对象表示，可通过 `Process.getInputStream()` 和 `Process.getErrorStream()` 方法访问。

这些进程可能需要向其输入流发送输入，并且也可能在其输出流、错误流或两者上产生输出。对这些外部进程处理不当可能导致意外异常、DoS 和其他安全问题。

尝试在空输入流上读取输入的进程将阻塞，直到提供输入为止。因此，在调用此类进程时必须提供输入。

外部进程的输出可能会耗尽为其输出流或错误流预留的可用缓冲区。发生这种情况时，Java 程序也可能阻塞外部进程，从而阻止 Java 程序和外部进程的任何前进进展。请注意，许多平台限制了输出流可用的缓冲区大小。因此，在调用外部进程时，如果该进程向其输出流发送任何数据，输出

