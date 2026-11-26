

```fortran
implicit none
#include <petsc/finclude/petscsys.h>
PetscInt start,len1
PetscScalar, target :: array(start:start+len1-1)
PetscScalar, pointer :: ptr(:)
ptr => array
end subroutine
```

波特兰集团 Fortran 编译器通过被调用函数的最后（隐藏）参数，向每个 Fortran 指针数组传递额外信息。在此系统中，PETSC_F90_2PTR_PROTO(ptrd) 已定义；在所有其他系统中，它不生成任何内容。上述用于 PetscScalar 一维数组的相同一般机制（经过修改）也适用于多维数组以及整数数组。人们可能会认为，既然支持使用 F90 数组特性，就无需继续支持与 F77 兼容的 VecGetArray()；然而，令人惊讶的是，大量 PETSc 用户仍在使用旧版本。

### 可移植的 Fortran 源文件和包含文件

Fortran 标准提供了一种对所有 Fortran 标准都安全的文件格式。该格式专用第一列的 `!`，第二至第五列仅使用数值，第六列可能使用延续字符 `&`，第七至第七十一列使用 Fortran 命令，第七十二列之后可能使用延续字符 `&`。只要库的包含文件和源代码遵循此格式，代码就可以用任何 Fortran 编译器编译。请注意，使用 C 作为注释字符或除 `&` 以外的任何符号作为延续字符都不可移植。与确保代码不超过第七十一列相关的一个问题是，Fortran 包含文件中的 CPP 宏定义可能比宏名称更长，从而将看似位于第七十一列的字符推过第七十一列。例如，取决于 Fortran 编译器特性和 PETSc 选项，PetscScalar 可能被定义为 `real (kind=selected_real_kind(10))`，这会使得用户声明如

```
PetscScalar ainput,broot,ccase,dnile,erank
```

在固定格式中非法。

### 在 Fortran 中表示 C 对象

PETSc 围绕一组具有多种后端实现的抽象对象设计。例如，PETSc 中表示线性算子的 Mat 对象在用户的 C 代码中表示为

```
typedef struct _p_Mat* Mat;
```

这种表示允许将矩阵实现的细节封装在用户代码范围之外。实际的 `_p_Mat` C 结构体包含各种数据记录以及函数指针，用于实现特定矩阵实现的所有矩阵功能。我们提供两种将 Mat 对象映射到 Fortran 的方法。在传统方法中，我们利用所有 Fortran 变量均通过指针传递（即，变量的地址被传递给子程序）这一事实。在 Fortran 端，对象则只是

```
#define Mat PetscFortranAddr
```

其中，与之前一样，PetscFortranAddr 根据内存地址的大小是 32 位或 64 位整数。这种方法的缺点是，在 Fortran 中所有 PETSc 对象都是同一类型，因此 Fortran 编译器无法检测类型不匹配。例如，使用向量对象调用 MatMult() 不会被标记为错误。因此，我们提供一种替代的配置时间方法，其中每个 PETSc 对象系列由 Fortran 派生类型定义并利用模块。

```
use petscmat
```

```
type(Mat) A
```

PETSc 模块中的相应定义简单为

```
type Mat
  PetscFortranAddr :: v
end type Mat
```

同样，Fortran 按指针传递参数处理的简单性意味着实际传递给 C 存根的仍然是足够大的整数以容纳 PETSc 对象（当然，这是一个指针）。事实上，此定义允许同一 Fortran 应用程序在某些文件中使用传统方法（作为整数）引用 Mat，在其他文件中使用现代方法（作为 Fortran 派生类型）。使用 Fortran 2003 时，不再需要使用适当大小的整数在 Fortran 中保存 C 指针。相反，可以使用结构

```
use iso_c_binding
type(c_ptr) :: A
```

直接保存 C 对象指针，或者可以使用

```
use iso_c_binding
type Mat
  type(c_ptr) :: v
end type Mat
```

### 在 Fortran 中处理函数回调

使用 C 编写的 PETSc 用户采用函数回调来利用 PETSc 的大部分功能。例如，要使用非线性求解器，用户提供一个定义非线性系统的 C 函数，

```
PetscErrorCode func(SNES snes,Vec x,Vec f,void* ctx)
{
/* evaluate a mathematical function putting the result into ctx
}
```

在主程序中，创建 PETSc 非线性求解器对象（称为 SNES）后，他们调用

```
SNESSetFunction(snes,r,func,ctx);
```

SNES 对象存储函数指针和函数上下文。然后，每当 PETSc 非线性求解器对象需要评估非线性函数时，它只需使用适当参数调用函数指针。由于函数指针存储在 SNES 对象中，多个求解器可以独立工作，各自使用自己的用户函数。Fortran 的用户界面与从 C 使用的几乎相同。用户提供一个 Fortran 函数，例如，

```
subroutine func(snes,x,f,ctx,ierr)
SNES snes
Vec x,f,
type(ctx) ctx
PetscErrorCode ierr
! evaluate a mathematical function putting the result into ctx
return
end
```

并在主程序中有

```
call SNESSetFunction(snes,r,func,ctx);
```

支持此接口的 PETSc 代码基本¹如下。

```
static struct {
PetscFortranCallbackId function;
PetscFortranCallbackId destroy;
PetscFortranCallbackId jacobian;
} _cb;
static PetscErrorCode oursnesfunction(SNES snes,Vec x,Vec f,
void *ctx)
{
PetscObjectUseFortranCallback((snes, _cb.function,(SNES*,Vec*,
Vec*, void*,&PetscErrorCode*),
(&snes,&x,&f,&ctx,&ierr)));
}
void STDCALL snessetfunction_(SNES *snes,Vec *r,
void (STDCALL *func)(SNES*,Vec*,Vec*,
void*,PetscErrorCode*),void *ctx,
PetscErrorCode *ierr)
{
*ierr = PetscObjectSetFortranCallback((PetscObject)*snes,
PETSC_FORTRAN_CALLBACK_CLASS,&cb_function,
(PetscVoidFunction)func,ctx);
if (*ierr) *ierr = SNESSetFunction(*snes,*r,oursnesfunction,
NULL);
}
```

¹PGI Fortran 编译器引入了一个额外的隐藏指针参数，我们从本示例中删除了该参数以简化说明。

例程 PetscObjectUseFortranCallback() 将 Fortran 函数指针和上下文记录在 SNES 对象中，在调用用户的 Fortran 函数时会检索它们。

除了如上所述为在 Fortran 中处理 C 对象（指针）引入 type(c_ptr) 之外，2003 标准还引入了 type(c_funptr)，它在 Fortran 中表示 C 函数。该标准还引入了 Fortran 函数指针以及在 C 和 Fortran 函数指针之间转换的方法。最重要的是，现在可以直接在 Fortran 代码中声明 C 函数，并让 Fortran 编译器自动生成从 Fortran 调用它所需的存根代码，而不是要求用户手动提供存根。例如，通过

```
function MyCfunction(a) result(output) bind(C,name="cfunction")
use iso_c_binding
integer(c_int) :: A,output
end function
```

声明一个带有单个 C int 输入并返回 int 的 C 函数。Fortran 2003 还提供 c_null_ptr 和 c_null_funptr，但仍不提供可在任何期望指针的地方传递的通用 NULL。将 C 绑定引入 Fortran 标准并未实际引入任何先前不可用的功能；它只是使不熟悉上述相对简单问题的人更简单地实现 C 和 Fortran 之间的接口。

### 提供 Fortran 接口定义

由于 C 提供允许在编译时检查参数类型的函数声明，Fortran 90 引入了在 Fortran 中起到类似作用的接口。

## 9.3 自动生成的 Fortran 功能

对于只有少数函数和数据类型的 C 包，可以手动生成适当的 Fortran 函数存根（可以使用

