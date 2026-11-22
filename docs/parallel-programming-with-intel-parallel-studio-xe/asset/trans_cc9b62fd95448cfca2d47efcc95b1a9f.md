

![](img/95510668a15e5b51abb9eb70491c7c24_353_0.png)

图 11-8: 检测到数据共享问题的源位置

检测到问题后，应调查变量的来源以及哪些其他函数正在使用它。查看调用堆栈会有所帮助。serial 变量在 draw_task 函数中实例化，并通过引用传递给 render_one_pixel 函数。

![](img/95510668a15e5b51abb9eb70491c7c24_353_1.png)

图 11-9: 线程数据共享事件窗口，显示并记录已检测到的事件

render_one_pixel 例程不是线程安全例程，因为它会修改传递给它的参数。serial 变量在所有线程之间共享，需要将其设为线程安全（你将在活动 11-5 中执行此操作）。

## 创建筛选器

此时，你可以使用调试器：

- 尝试解决问题，重新编译程序，并再次运行分析。
- 在代码中进一步单步执行以帮助你的调查。这里你正在“逐步执行”导致数据竞争条件的代码。
- 抑制此检测并查找下一个错误。

你可能会发现采用第二种方法更有趣——也就是说，继续调查以全面了解共享变量造成的损害。

要筛选出来自 `serial` 变量的问题，请在线程数据共享事件窗口中右键单击其中一个事件，然后选择添加筛选器。选项“添加筛选器 ➤ 到此数据对象”将抑制所有来自 `serial` 变量的事件（参见图 11-10）。创建筛选器后，它将列在线程数据共享筛选器窗口中（参见图 11-11）。

![](img/95510668a15e5b51abb9eb70491c7c24_354_0.png)

![](img/95510668a15e5b51abb9eb70491c7c24_354_1.png)

为 `serial` 插入筛选器后，你可以继续调试。你会发现，大多数数据竞争涉及从 `draw_task` 通过参数传递给每个线程的数据。

你会发现，有一个数据竞争值得特别提及。`mbox` 变量是一个数组（参见图 11-12）。为数组创建筛选器后，你可以调整筛选器的范围，使其跨越数组的地址空间。这意味着 `mbox` 变量的任何元素上的任何数据竞争都将被筛选掉。

![](img/95510668a15e5b51abb9eb70491c7c24_355_0.png)

图 11-12: 源自 mbox 变量的数据竞争

## 活动 11-4：检测和筛选数据竞争

在此活动中，你将使用 Intel 编译器构建代码，并添加特殊选项以支持并行调试。将检测到数据竞争，你将创建一个筛选器，以便忽略数据竞争事件。如果你使用 Windows，请使用步骤 1–7；如果你使用 Linux，请使用步骤 8–14。

### PDE-Windows

- 1. 突出显示两个项目，build_with_openmp 和 tachyon_commun。按 Alt+F7 打开项目属性页，并确保设置了以下选项：
  - Intel 调试 > 并行调试环境：自动
  - C/C++ > 调试 > 启用并行调试检查：是
- 2. 使用菜单生成 > 生成 build_with_openmp 重新生成调试版本。
- 3. 确保未选择序列化按钮！
- 4. 单击数据共享分析按钮。
- 5. 按 F5 开始调试程序。程序应在数据竞争处停止（可能是在 `render_one_pixel` 中的 `serial++` 函数）。再次按 F5。
- 6. 在线程数据共享事件窗口中，突出显示该事件，并从上下文菜单中选择添加筛选器 ➤ 到此数据对象。
- 7. 按 F5。程序将忽略与步骤 6 中标识的对象关联的所有事件，并将在下一个数据竞争处停止。

### IDB-Linux

- 8. 重新生成调试版本（注意额外命令）：
  ```
  export CXXFLAGS="-debug parallel"
  make clean
  make build_openmp_debug
  ```
- 9. 启动调试器：
  ```
  idb -args tachyon.with_openmp dat/balls.dat &
  ```
- 10. 确保未选择序列化按钮。
- 11. 选择并行 ➤ 启用检测以启用数据竞争检测。
- 12. 按 F5 开始调试程序。程序应在数据竞争处停止（可能是在 `render_one_pixel` 中的 `serial++` 函数）。再次按 F5。
- 13. 在线程数据共享事件窗口中，突出显示该事件，并从上下文菜单中选择添加筛选器 ➤ 到此数据对象。
- 14. 按 F5。程序将忽略与步骤 6 中标识的对象关联的所有事件，并将在下一个数据竞争处停止。

## 修复数据竞争

在识别出数据竞争后，你现在需要想出一个解决方案。清单 11-2 提供了一种可能性。如果你在声明 `ison`、`serial`、`mboxsize` 和 `local_mbox` 之前，使用 `#pragma omp parallel` 构造放置并行区域的开始，则每个变量都将变为线程局部。

## 清单 11-2：通过移动并行区域修复数据竞争

```
static void draw_task( void)
{
    // Start a parallel region
    #pragma omp parallel
    {
        // Each thread will have its own copy of these variables
        int ison = 1;
        unsigned int serial = 1;
        unsigned int mboxsize = sizeof(unsigned int)*(max_objectid() + 20);
        unsigned int *local_mbox = (unsigned int *) alloc(mboxsize);
        memset(local_mbox, 0, mboxsize);
        // Workshare the loops between the threads
        #pragma omp for
        for (int y = starty; y < stopy; y++) {
        if ( ison ) {
            drawing_area drawing(startx, totaly - y, stopx-startx, 1);
            for ( int x = startx; x < stopx; x++ ) {
                color_t c = render_one_pixel (x, y, local_mbox, serial, startx,
                stopx, starty, stopy);
                drawing_put_pixel(c);
            }
            ison = (video->next_frame()? 1 : 0);
        }
        }
    }
    return;
}
```

重新编译并重新运行应用程序后，图像应该完全干净。如果你再次运行数据共享分析，仍会检测到一些问题。这些问题主要与图像显示相关，在实际中与图像生成无关，因此这里不会予以解决。

## 活动 11-5：修复 OpenMP 数据竞争

在此活动中，你将修复数据竞争。然而，经过更仔细的检查，图像仍有瑕疵。如果你使用 Windows，请使用步骤 1–5；如果你使用 Linux，请使用步骤 6–10。

### PDE-Windows

- 1. 打开 build_with_openmp.cpp 文件，并使用清单 11-2 中的代码替换 draw_task 函数。
- 2. 从菜单生成 ➤ 生成 build_with_openmp 生成调试版本。
- 3. 按 Ctrl+F5 运行程序。
- 4. 将图像与活动 11-1 中的图像进行比较。你应该注意到质量下降。
- 5. 使用 PDE 查看是否仍存在任何数据竞争。（参见活动 11-4 中的步骤 2–5。）

### IDB-Linux

- 6. 打开 build_with_openmp.cpp 文件，并使用清单 11-2 中的代码替换 draw_task 函数。
- 7. 生成调试版本：
  ```
  export CXXFLAGS="-debug parallel"
  make build_openmp_debug
  ```
- 8. 运行程序：
  ```
  ./tachyon_with_openmp dat/balls.dat
  ```
- 9. 将图像与活动 11-1 中的图像进行比较。你应该注意到质量下降。
- 10. 使用调试器查看是否仍存在任何数据竞争。（参见活动 11-4 中的步骤 2–5。）

使用抑制筛选器提供了一种检测和查找代码中数据竞争的简单模型。然而，此模式有一个副作用：由于每个文件都参与数据共享检测，因此会有较高的性能开销。更高效的方法是使用焦点筛选器。

## 使用焦点筛选器检查选定的代码部分

在处理更复杂的示例时，专注于特定区域可能是一种更高效的工作方式。在抑制模式下，数据竞争检测适用于使用 Intel 编译器插桩的每个文件。这可能会导致生成大量需要检查的事件。如果你正在处理由多个开发人员编写的大型项目，你可能希望只关注你自己编写的代码。你可以在调试器中通过将其设置为焦点模式来实现这一点。

要启用焦点模式，请在线程数据共享事件窗口中选择使用筛选器集（焦点）➤ 焦点（参见图 11-13）。

在添加和创建任何筛选器之前，你可以修改代码示例以修复你已经知道的一些数据竞争。在清单 11-3 中，serial 和 ison 堆栈变量在 #pragma omp 语句中被声明为 firstprivate。这样做，每个线程都会获得这些变量的自己的初始化副本。

