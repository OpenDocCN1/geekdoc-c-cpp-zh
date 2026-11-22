

## 清单 11-3：由 Tachyon 示例生成的图像

![](img/95510668a15e5b51abb9eb70491c7c24_359_0.png)

```cpp
// This code fixes some of the data races but not all of them!
// WARNING: THERE ARE STILL SOME DATARACES IN HERE
static void draw_task( void )
{
    unsigned int serial = 1;
    int ison = 1;
    unsigned int mboxsize = sizeof(unsigned int) * (max_objectid() + 20);
    unsigned int * local_mbox = (unsigned int *) alloca(mboxsize);
    memset(local_mbox, 0, mboxsize);
    // Each thread has its own initialized copy of serial and ison
    #pragma omp parallel for firstprivate(serial, ison)
    for (int y = starty; y < stopy; y++) {
        if (ison) {
            drawing_area drawing(startx, totaly - y, stopx - startx, 1);
            for (int x = startx; x < stopx; x++) {
                color_t c = render_one_pixel(x, y, local_mbox, serial,
                                             startx, stopx, starty, stopy);
                drawing.put_pixel(c);
            }
            ison = video->next_frame();
        }
    }
    return;
}
```

请注意，现在运行程序会生成近乎完美的图像。但是，如果放大图像，您会发现一些像素的颜色仍然不正确，如图 11-14 所示。

## 图 11-14：仔细检查显示某些像素不正确

![](img/95510668a15e5b51abb9eb70491c7c24_360_0.png)

## 创建筛选器

在运行数据共享分析之前，您必须定义感兴趣的区域。出于本练习的目的，局部变量 local_mbox 未被声明为 firstprivate，因此所有线程仍在共享它。任何称职的程序员此时都应该已经修复了这个问题，但它被忽略了；因此，数据共享错误仍然存在。

在插入任何类型的筛选器之前，您应该识别使用 local_mbox 的函数链。该变量首先在 render_one_pixel 函数中使用，该函数反过来将引用传递给 trace、intersect_object 和 grid_intersect 函数。

要插入筛选器：

- 1. 右键单击“线程数据共享筛选器”窗口，然后选择“新建代码范围筛选器”。
- 2. 指定函数 {,.build_with_openmp.exe}function_name。

为 trace、intersect_object、grid_intersect 和 render_one_pixel 中的每个函数执行此操作后，窗口将类似于图 11-15。

![](img/95510668a15e5b51abb9eb70491c7c24_360_1.png)

## 图 11-15：线程数据共享筛选器窗口

最初创建筛选器时，其状态将标记为挂起。一旦启动调试会话，筛选器的状态将更改为活动。

启用数据竞争分析和调试后，首先检测到的问题是在 grid.cpp 的 grid_intersect 函数中。变量 ry->mbox 最初源自前面提到的 local_mbox 堆栈变量：

```cpp
static void grid_intersect(grid * g, ray * ry)
{
// .
// code omitted
// .
    while (1) {
        if (tmax.x < tmax.y && tmax.x < tmax.z) {
            cur = g->cells[voxindex];
            // iterate through a linked list
            while (cur != NULL) {
                if (ry->box[cur->obj]->id != ry->serial) {
                    // THIS CODE CAUSES A DATA RACE!
                    ry->mbox[cur->obj]->id = ry->serial;
                    cur->obj->methods->intersect(cur->obj, ry);
                }
                // go to next link in the list
                cur = cur->next;
            }
        }
        // code omitted
        // .
    }
}
```

## 活动 11-6：使用焦点筛选器

在本活动中，您将修复一些数据竞争。您将创建一个筛选器，专注于捕获四个函数中的数据竞争。如果使用 Windows，请使用步骤 1–6；如果使用 Linux，请使用步骤 7–12。

## PDE-Windows

- 1. 打开 build_with_openmp.cpp 文件，并使用清单 11-3 中的代码替换 draw_task 函数。
- 2. 从菜单“生成”➤“生成 build_with_openmp”生成调试版本。
- 3. 右键单击“线程数据共享事件”窗口，然后选择“使用筛选器集（焦点）”➤“焦点”。
- 4. 右键单击“线程数据共享筛选器”窗口，然后选择“新建代码范围筛选器”。在“整个函数”字段中，添加文本 {,.build_with_openmp.exe}render_one_pixel，然后单击“确定”。
- 5. 使用以下函数名称重复步骤 4：
- {,.build_with_openmp.exe}trace
- {,.build_with_openmp.exe}intersect_objects
- {,.build_with_openmp.exe}grid_intersect
- 6. 按 F5 调试程序。

## IDB-Linux

- 7. 打开 build_with_openmp.cpp 文件，并使用清单 11-3 中的代码替换 draw_task 函数。
- 8. 生成调试版本：
  ```
  export CXXFLAGS="-debug parallel"
  make build_openmp_debug
  ```
- 9. 右键单击“线程数据共享事件”窗口，然后选择“使用筛选器集（焦点）”➤“焦点”。
- 10. 右键单击“线程数据共享筛选器”窗口，然后选择“新建代码范围筛选器”。在“整个函数”字段中，添加文本 {,.build_with_openmp.exe}render_one_pixel。
- 11. 使用以下函数名称重复步骤 4：
- {,.build_with_openmp.exe}trace
- {,.build_with_openmp.exe}intersect_objects
- {,.build_with_openmp.exe}grid_intersect
- 12. 按 F5 调试程序。

## 修正 mbox 数据竞争

此时，您必须决定在哪里进行修复——是在并行化循环中，还是在检测到问题的函数中。

修复错误的一种方法是在数据竞争之前立即插入 #pragma critical 语句。共享变量被使用了两次，因此添加名为 localID 的局部变量即可：

```cpp
#pragma critical
int localID = cur->obj_id;
if (ry->mbox[localID] == ry->serial) {
    ry->mbox[localID] = ry->serial;
```

代码现在是线程安全的，但在代码中插入临界区会引入性能惩罚，因为任何时候只有一个线程可以访问此代码；所有其他线程都必须等待。更好的解决方案是为每个线程创建一个独立缓冲区。清单 11-4 正是这样做的。

清单 11-4 中的代码定义了一个新的 ParameterForRendering 类，其成员项 _ison、_serial、_mboxsize 和 _local_mbox 用于替换原始堆栈变量。_local_mbox 的初始化代码已从其原始位置移动到构造函数 ParameterForRendering(unsigned int box_size) 中。

还实现了 ParameterForRendering (const ParameterForRendering& input) 拷贝构造函数，因为编译器将在 firstprivate 子句中隐式调用它。

原始堆栈变量被 ParameterForRendering pars(mboxsize) 对象的实例化所替换。反过来，该对象在 #pragma omp for 循环中被声明为 firstprivate，为每个线程创建一个对象。

OpenMP 循环中添加了 schedule (dynamic) 调度子句。使用此调度循环运行代码时，您会发现每个光栅的绘制时间相等。在原始程序中，有些光栅完成得比其他光栅早得多。

![](img/95510668a15e5b51abb9eb70491c7c24_363_0.png)

## 清单 11-4：使用对象传递参数

```cpp
// A new class used to hold the former stack variables
class ParameterForRendering {
public:
    int     _ison;
    unsigned int _serial;
    unsigned int _mboxsize;
    unsigned int *_local_mbox;

public:
    // constructor
    ParameterForRendering(unsigned int box_size) :
        _ison(1),
        _serial(),
        _mboxsize(box_size),
        _local_mbox(NULL) {
        _local_mbox = (unsigned int *) malloc(_mboxsize);
        memset(_local_mbox, 0, _mboxsize);
    }

    // copy constructor
    ParameterForRendering(const ParameterForRendering &input) :
        _ison(input._ison),
        _serial(input._serial),
        _mboxsize(input._mboxsize),
        _local_mbox(NULL) {
        _local_mbox = (unsigned int *) malloc(_mboxsize);
        memset(_local_mbox, 0, _mboxsize);
    }

    // destructor
    ~ParameterForRendering() {
        free (_local_mbox);
    }
};

static void draw_task(void)
{
    unsigned int mboxsize = sizeof(unsigned int) * (max_objectid() + 20);

    // instantiate class object
    ParameterForRendering pars(mboxsize);

    // share loop iterations between threads
    // each thread gets its own initialized copy of 'pars'
    #pragma omp parallel for firstprivate (pars) schedule (dynamic)
    for (int y = starty; y < stopy; y++) {
```

