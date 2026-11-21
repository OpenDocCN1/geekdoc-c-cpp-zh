


INTEGER RETERR

INTEGER MAXDAT
PARAMETER (MAXDAT = 200)
LOGICAL DATOK
REAL HISDAT(MAXDAT)
SAVE HISDAT

RETERR = 0

C CHECK INPUT
IF (N .GT. MAXDAT) THEN
   RETERR = 1
   GO TO 90
END IF

C CHECK AGAINST HISDAT.
CALL DATCHK (NEWDAT, N, HISDAT, DATOK)
IF (.NOT. DATOK) THEN
   RETERR = 2
   GO TO 90
END IF
GO TO 10

ENTRY CALFST (NEWDAT, N)
C PROCESS NEWDAT
10 CALL PDAT (NEWDAT, HISDAT)
CONTINUE
END SUBROUTINE

要替换 ENTRY 语句，可以创建一个模块。在 contains 语句之前声明具有 save 属性的变量。这使得它们的作用域为整个模块，如下一个示例所示。转换代码的一种方法是编写两个不同的模块子程序：

### 列表 15.2：模块 data_mod

```
module Data_mod
   implicit none

   integer, parameter :: MAXDAT = 200
   real, save :: hisdat(MAXDAT)

   ! return codes.
   enum, bind(C)
   enumerator :: CALSLO_SUCCESS = 0, CALSLO_BAD_SIZE, &
   CALSLO_BAD_DATA
end enum

! Declare a generic interface to both routines.
interface Calc_dat
module procedure Calslo , Calfst
end interface Calc_dat

contains

subroutine Calslo (newdat, retrr)
   real , intent (in out) :: newdat(:)
   integer , intent (out) :: retrr

logical :: datok

retrr = CALSLO_SUCCESS
! check array size; process and report errors.
if (size (newdat) > MAXDAT) then
   retrr = CALSLO_BAD_SIZE
else
   call Datchk (newdat, datok)
   if (.not. datok) then
      retrr = CALSLO_BAD_DATA
   else
      call Calfst(newdat)
   end if
end if
end subroutine Calslo

subroutine Calfst (newdat)
   real , intent (in out) :: newdat(:)

   call Pdat (newdat, hisdat)
end subroutine Calfst

end module Data_mod
```

作为将过程拆分为两个独立过程的替代方案，可以使用单个过程，向其参数列表添加一个变量，并根据其值分支到相应的代码。

Fortran 2008 标准将 ENTRY 语句降级为即将废弃的特性。

## 186. 使用结构化代码替换备用返回。

备用返回特性允许你指定，从子程序返回时，程序执行分支到特定的带标签语句，而不是正常继续执行下一条顺序可执行语句。你可以通过在子程序调用中将带星号前缀的标签作为实际参数来实现这一点。在被调用的过程中，与标签对应的虚拟参数用星号指示。你使用 return 语句后跟一个整数来指定返回时所需分支的标签，该整数表示备用返回的序数位置，即语句 return 1 导致程序分支到第一个备用返回标签，return 2 分支到第二个，以此类推。例如，以下是带备用返回参数的子程序调用的轮廓形式：

```
CALL INTSCT (ORIG, VECT, PLANE, INTPNT,
     + *100, *200)
     GO TO 500

100 CONTINUE
     CALL LOGERR ("Intersect: parallel")
     GO TO 500

200 CONTINUE
     CALL LOGERR ("Intersect: no intersect")

C CONTINUING NORMAL EXECUTION
500 CONTINUE

SUBROUTINE INTSCT (PT, VEC, PLANE, INTER, *, *)
     REAL PT(3), VEC(3), PLANE (3, 3), INTER(3)
     INTEGER CALSTA

     CALL PARLEL (PT, VEC, PLANE, CALSTA)

C     ! RETURN AND BRANCH TO LABEL 100
     IF (CALSTA /= 0) RETURN 1

C     CALL CALINT (PT, VEC, PLANE, CALSTA)
C     ! RETURN AND BRANCH TO LABEL 200
     IF (CALSTA /= 0) RETURN 2

C     ! RETURN TO NORMAL EXECUTION
     RETURN
END SUBROUTINE
```

你可以轻松地通过从被调用子程序返回一个整数变量，然后使用 select case 构造来执行所需代码，从而替换备用返回：

```
enum, bind(C)
     enumerator :: PARAL = 1, NO_INTERSECT
end enum

call Intersect (orig, vect, plane, intpnt, return_stat)
select case (return_stat)
case (PARALLEL)
   call Log_error ("Intersect: parallel")
case (NO_INTERSECT)
   call Log_error ("Intersect: no intersect")
case default
   ... normal execution
end select
```

备用返回特性最早在 Fortran 90 中被指定为即将废弃的特性，并在 Fortran 2003 和 Fortran 2008 中继续保留此状态。

## 187. 使用 case 或块 if 构造替换算术 if 语句。

算术 if 语句为程序执行的继续指定了三个不同的分支。它通过三个语句标签来实现这一点，这些标签分别对应当数值表达式的值小于、等于或大于 0 时程序将分支到的位置。

```
10 IF (INT (x)) 10, 20, 30
   PRINT *, " left hemisphere"
   GO TO 40
20 PRINT *, " near axis"
   GO TO 40
30 PRINT *, " RIGHT HEMISPHERE"
40 CONTINUE
```

改用 if –elseif–else–endif 或 select case 构造

```
if (abs (x) < epsilon) then
   print *, "near axis"
else if (x < 0.0) then
   print *, " left hemisphere"
else
   print *, "right hemisphere"
end if
```

Fortran 90 标准将算术 if 语句声明为过时特性；Fortran 2003 和 Fortran 2008 标准也继续如此。

## 188. 使用 case 构造替换计算 GOTO 语句。

你可以使用计算 GOTO 语句根据整数表达式的值分支到程序的不同部分。

```
DO 100 I = 1, NELEMS
   NCOLOR = INT ( ( TEMP(I)/MAXTMP ) * 3.0 ) + 1
NCOLOR = MIN0 (MAX0 (NCOLOR, 1), 3)
GO TO (10, 30, 50), NCOLOR
10 COLOR(I) = BLACK
GO TO 100
30 COLOR(I) = GREEN
GO TO 100
50 COLOR(I) = RED
GO TO 100
100 CONTINUE
```

替换此特性最合理的方法是使用 select case 构造。

```
do i = 1, number_of_elements
 ncolor = int ( (temp(i) / maxtemp) * 3.0 ) + 1
 ncolor = min (max (ncolor , 1), 3)
 select case (ncolor)
 case (1)
 color(i) = BLACK
 case (2)
 color(i) = GREEN
 case (3)
 color(i) = RED
 case default
 end select
 end do
```

此特性最早在 Fortran 95 标准中被声明为即将废弃的特性，并在 Fortran 2003 和 Fortran 2008 标准中继续保留此状态。

## 189. 使用结构化构造替换赋值 GOTO。

赋值 GOTO 语句允许你将标签号赋给整数变量，然后从特定形式的 GOTO 语句分支到该标签。

```
INTEGER ISTAGE, FAIL_PHASE_1, FAIL_PHASE_2,
+ SUCCESS
 PARAMETER (FAIL_PHASE_1=20, FAIL_PHASE_2=30,
+ SUCCESS=100)
 ASSIGN SUCCESS TO ISTAGE
 CALL PHASE1 (N, DAT, RETVAL)
 IF (RETVAL .NE. 0) THEN
 ASSIGN FAIL_PHASE_1 TO ISTAGE
 GO TO 10
 END IF
 CALL PHASE2 (N, DAT, RETVAL)
 IF (RETVAL .NE. 0) THEN
 ASSIGN FAIL_PHASE_2 TO ISTAGE
 GO TO 10
 END IF

10 GO TO ISTAGE (FAIL_PHASE_1, FAIL_PHASE_2,
+ SUCCESS)
20 PRINT *, "PHASE1 failed"
PRINT *, "no recovery"
GO TO 100
30 PRINT *, "PHASE2 failed"
PRINT *, "use PHAS3A"
CALL PHAS3A (N, DAT)
GO TO 100
100 CONTINUE
```

如以下简短示例所示，你可以使用 select case 构造来替代此特性。

```
enum, bind(C)
enumerator :: FAIL_PHASE_1 = 1, FAIL_PHASE_2
end enum
istage = 0
call Phase1 (n, dat, retval)
if (retval /= 0) then
istage = FAIL_PHASE_1
else
call Phase2 (n, dat, retval)
if (retval /= 0) istage = FAIL_PHASE_2
end if

select case (istage)
case (FAIL_PHASE_1)
print *, "Phase1 failed"
print *, "no recovery"
case (FAIL_PHASE_2)
print *, "Phase2 failed"
print *, "use Phas3a"
call Phas3a (n, dat)
case default
end select
```

在将赋值 GOTO 用于模拟内部过程的情况下，只需使用内部过程即可。

Fortran 90 标准将此特性声明为过时特性；从 Fortran 95 开始，它已成为已删除特性。

## 190. 使用内部过程替换语句函数。

语句函数是单行代码，是一种接受参数、执行计算并返回值的赋值语句。你需要将它们放在程序单元的说明语句之后、可执行语句之前。

以下是示例代码，用于计算曲线的局部曲率，已知其 y 坐标相对于 x 坐标的一阶和二阶导数：

```
CURV (YP, YPP) = YPP / ((1.0 + YP * YP) *
+ SQRT (1.0 + YP * YP) )
```

在整个程序单元中，你可以按以下方式引用该函数：

```
LCURV = CURV (DER1, DER2)
```

要替换语句函数，请编写一个内部函数。

```
subroutine Some_subroutine ()
...
lcurv = ... curv (der1, der2)
...
contains
function curv (yp, ypp) result (ret_val)
real, intent (in) :: yp, ypp
real :: ret_val
ret_val = ypp / ((1.0 + yp * yp) * &
sqrt (1.0 + yp * yp) )
end function curv
end subroutine Some_subroutine
```

从 Fortran 95 标准开始，语句函数一直是即将废弃的特性。

## 191. 使用普通 I/O 和 stop 语句替换 PAUSE 语句。

你可以使用 PAUSE 语句暂停程序的执行。然后它会以处理器定义的方式等待操作员干预。

```
PAUSE 'REMOVE TAPE 1, MOUNT TAPE 2'
```

此功能很少使用。标准委员会从 FORTRAN 77 开始将其声明为即将废弃的特性，并从 Fortran 95 开始将其删除。如果需要，你可以通过向标准输出写入语句并从标准输入读取来实现相同目的：

```
character (len=1) :: temp_char
write (*, "(a)", advance = "no") &
"Terminate operation? (Y/N): "
read (*, *) temp_char


