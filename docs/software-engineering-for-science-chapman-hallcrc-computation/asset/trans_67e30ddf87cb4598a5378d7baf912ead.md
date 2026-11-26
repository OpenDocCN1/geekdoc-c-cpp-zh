
PetscEnum INSERT_VALUES
parameter (INSERT_VALUES=1)
PetscEnum ADD_VALUES
parameter (ADD_VALUES=2)
```

虽然必须注意在 C 和 Fortran 代码中使用相同的整数值。较新版本的 Fortran 通过以下方式支持枚举：

```
ENUM InsertMode
ENUMERATOR :: INSERT_VALUE
ENUMERATOR :: ADD_VALUE
END ENUM
ENUM, BIND(C) :: InsertMode
```

这会自动确保在 Fortran 中分配的值与 C 枚举中的值匹配。

## 编译时和运行时常量：

如上所示，Fortran 的 parameter 语句可用于设置 C 和 Fortran 之间必须匹配的编译时常量。那运行时常量呢？这些通常通过使用公用块来处理，公用块的条目在包初始化时从 C 值初始化。例如，以下是 PETSc 处理运行时值 PETSC_COMM_WORLD 的方式。在 Fortran 包含文件中，我们定义

```
MPI_Comm PETSC_COMM_WORLD
common /petscfortran/ PETSC_COMM_WORLD
```

然后在 PetscInitialize() 中在 C 中定义 PETSC_COMM_WORLD 后，它会调用 Fortran 子程序

```
subroutine PetscSetCommonBlock(c1)
implicit none
#include <petsc/finclude/petscsys.h>
integer c1
PETSC_COMM_WORLD = c1
return
end
```

以将值存储在 Fortran 公用块中。如果愿意牺牲纯 Fortran 77 代码的可移植性，则这些值可以存储在模块中而不是公用块中。将 Fortran 运行时常量最初传递给 C 的处理方式类似，只是 Fortran 代码调用 C 并传递所需值。例如，

```
subroutine PetscSetFromCommonBlock()
implicit none
#include <petsc/finclude/petscsys.h>
call PetscSetFortranBasePointers(PETSC_NULL_CHARACTER,
PETSC_NULL_INTEGER,PETSC_NULL_DOUBLE,PETSC_NULL_OBJECT,
PETSC_NULL_FUNCTION)
return
end
```

将公用块中的地址传递给 C。

```
PetscChar(80) PETSC_NULL_CHARACTER
PetscInt PETSC_NULL_INTEGER
PetscFortranDouble PETSC_NULL_DOUBLE
PetscObject PETSC_NULL_OBJECT
external PETSC_NULL_FUNCTION
common /petscfortran/ PETSC_NULL_CHARACTER,
PETSC_NULL_INTEGER,
PETSC_NULL_DOUBLE,
PETSC_NULL_OBJECT
```

以下从 Fortran 调用的 C 子程序随后将 Fortran 公用块地址和外部函数的值放入全局 C 变量中。

```
void STDCall petscsetfortranbasepointers_(char *fnull_character
PETSC_MIXED_LEN(len),
void *fnull_integer,
void *fnull_double,
void *fnull_object,
void (*fnull_func)(void)
PETSC_NULL_END_LEN(len))
{
PETSC_NULL_CHARACTER_Fortran = fnull_character;
PETSC_NULL_INTEGER_Fortran = fnull_integer;
PETSC_NULL_DOUBLE_Fortran = fnull_double;
PETSC_NULL_OBJECT_Fortran = fnull_object;
PETSC_NULL_FUNCTION_Fortran = fnull_func;
}
```

请注意，由于传统 Fortran 没有将公用块变量声明为函数指针的概念，PETSC_NULL_FUNCTION 仅使用 external 标记声明。这种在 Fortran 中管理空指针用法的结构是必需的，因为 Fortran 没有通用 NULL 的概念。相反，需要为每种数据类型定义一个 NULL；然后在从 Fortran 调用的 C 桩中，特定的 NULL 数据类型将转换为 C NULL，例如，

```
void STDCall matcreateaseqaj(MPI_Comm *comm,PetscInt *m,
PetscInt *n,PetscInt *nz,
PetscInt *nnz,Mat *newmat,
PetscErrorCode *ierr)
{
if ((void*)(uintptr_t)nz == PETSC_NULL_INTEGER_Fortran)
    { nz = NULL; }
*ierr = MatCreateSeqAIJ(MPI_Comm_f2c((MPI_Fint*)comm),*m,*n,
                        *nz,nnz,newmat);
}
```

PETSc 还具有许多类似于 MPI_COMM_WORLD 的运行时常量，例如 PETSC_VIEWER_STDOUT_WORLD，这些常量的处理方式类似，但在 Fortran 中是编译时常量。在 Fortran 中，它们通过 parameter 语句定义为整数。

```
PetscFortranAddr PETSC_VIEWER_STDOUT_WORLD
parameter (PETSC_VIEWER_STDOUT_WORLD = 8)
```

然后 C 桩检查输入是否是这些特殊值之一，并转换为相应的运行时 C 值，例如，

```
#define PetscPatchDefaultViewers_Fortran(v,n,v)
{
if (((*PetscFortranAddr*)vin) == PETSC_VIEWER_DRAW_WORLD_FORTRAN){
    v = PETSC_VIEWER_DRAW_WORLD;
} else if (((*PetscFortranAddr*)vin) == PETSC_VIEWER_DRAW_SELF_FORTRAN){
    v = PETSC_VIEWER_DRAW_SELF;
} else if (((*PetscFortranAddr*)vin) == PETSC_VIEWER_STDOUT_WORLD_FORTRAN){
    v = PETSC_VIEWER_STDOUT_WORLD;
} else ...
} else {
    v = *vin;
}
}
void STDCALL vecview_(Vec *x,PetscViewer *vin,PetscErrorCode *ierr)
{
PetscViewer v;
PetscPatchDefaultViewers_Fortran(v,n,v);
*ierr = VecView(*x,v);
}
```

传统 Fortran 到 C 数组的指针：PETSc 在其 API 中广泛使用数组指针，以允许高效的程序员访问“原始”数据结构。例如，

```
double *x;
Vec v;
VecGetArray(v,&x);
```

这使用户能够直接访问向量中的局部值。传统 Fortran 没有数组指针的概念，这将严重限制从传统 Fortran 使用 PETSc 的一些功能。幸运的是，同样，尽管对此类功能没有 Fortran 标准，但它仍然可以实现，并且在 PETSc 中已使用超过 20 年。在用户的 Fortran 代码中，声明了一个大小为一的数组，以及一个足够长的整数，以便从该数组偏移量访问内存空间中的任何位置（`PetscOffset` 在 32 位内存系统中是 32 位整数，在 64 位内存系统中是 64 位整数）。

```
Vec X
PetscOffset lx_i
PetscScalar lx_v(1);
```

然后他们调用，例如，

```
call VecGetArray(X,lx_v,lx_i,ierr)
call InitialGuessLocal(lx_v(lx_i),ierr)
call VecRestoreArray(X,lx_v,lx_i,ierr)
```

其中 InitialGuessLocal 定义为，例如，

```
subroutine InitialGuessLocal(x,ierr)
implicit none
PetscInt xs,xe,ys,ye
common /pdata/ xs,xe,ys,ye
PetscScalar x(xs:xe,ys:ye)
PetscErrorCode ierr
```

! 计算 x() 局部部分中的条目

这种方法利用了传统 Fortran 按指针而非按值传递的事实，并且在传递数组指针时不区分一维数组和多维数组。管理此功能的 PETSc C 子程序类似于以下代码

```
void STDCall vecgetarray_(Vec *x,PetscScalar *fa,size_t *ia,
PetscErrorCode *ierr)
{
PetscScalar *lx;
*ierr = VecGetArray(*x,&lx); if (*ierr) return;
*ierr = PetscScalarAddressToFortran(fa,lx,ia);
}
```

其中

```
PetscErrorCode PetscScalarAddressToFortran(PetscScalar *base,
PetscScalar *addr,
{
size_t   tmp1 = (size_t) base,tmp2;
size_t   tmp3 = (size_t) addr;

if (tmp3 > tmp1) {/* C address is larger than Fortran
                   address */
tmp2 = tmp3 - tmp1/sizeof(PetscScalar);
*ia =  tmp2;
} else { /* Fortran address is larger than C address */
tmp2 = (tmp1 - tmp3)/sizeof(PetscScalar);
*ia = -((size_t) tmp2);
}
}
```

它计算 Fortran（虚拟）数组与实际 C 数组之间的适当有符号位移。虽然这可能看起来像是一个危险的“指针”技巧，但在我们可访问的所有系统上已运行超过 20 年。一个注意事项是，如果 Fortran 编译器支持数组“越界”检查，则必须关闭此功能（例如，IBM Fortran 编译器有一个命令行选项来启用此检查）。

## F90 到 C 数组的数组指针：

使用 Fortran 90 数组指针后，可以简化诸如 VecGetArray() 之类子程序的 Fortran 用户界面，变为

```
PetscScalar,pointer :: lx_v(:)
Vec X
```

call VecGetArrayF90(X,lx_v,ierr)

这在 PETSc 中由以下 C 桩实现

```
void STDCall vecgetarrayf90_(Vec *x, F90ArrayId *ptr,int *ierr
PETSC_F90_2PTR_PROTO(ptrtd))
{
PetscScalar *fa;
PetscInt   len,one = 1;
*ierr = VecGetArray(*x,&fa);      if (*ierr) return;
*ierr = VecGetLocalSize(*x,&len); if (*ierr) return;
*ierr = F90ArrayIdCreateScalar(fa,&one,&len,ptr)
PETSC_F90_2PTR_PARAM(ptrtd));
}
```

它调用 Fortran 子程序

```
subroutine F90ArrayIdCreateScalar(array,start,len1,ptr)
```
