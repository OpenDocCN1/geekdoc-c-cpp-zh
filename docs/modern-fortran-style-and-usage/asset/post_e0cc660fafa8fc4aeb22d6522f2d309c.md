
Here are specific characteristics about type-bound procedure accessibility:

- Unless specifically declared to be private using the private keyword in the definition of a derived type, type-bound procedures are public. Moreover, even if the specific procedures are assigned the private attribute, the generic procedure, assignment, or user-defined operator to which they are bound can be given the public attribute when it is specified as being generic.

- To have public accessibility, type-bound procedures need not be specifically assigned the public attribute in a public statement even if the default accessibility of a module is private. The type, however, must be public.

- Type-bound procedures are accessible via association of a module even if the binding name is not listed among the entities following the only option of a use statement. The type it is bound to, though, must be accessible. A use statement to obtain this access could be as follows:

```
use Pt2d_mod, only : pt2d_t
```

Invocation: pass and nopass Here is code that invokes binding Get_length, which causes a reference to specific procedure Comp_dist.

```
type (pt2d_t) :: point_a, point_b
real :: distance
```

```
! Invoke binding name
distance = point_a%Get_length (point_b)
```

Each type-bound procedure and procedure component possesses by default the pass attribute. This means that the object is passed as an actual argument, and that argument, again by default, corresponds to the first dummy argument of the specific procedure interface. In the case of subroutine Comp_dist, the data reference is point_a.

Alternatives to the pass attribute are pass (arg-name) and nopass. The first provides a method of designating a dummy argument other than the first as the one to pass as the object. Here, the second argument of procedure Comp_dist is the one passed:

```
procedure, pass (point_2) :: Get_length => Comp_dist
distance = point_b%Get_length (point_a)
```

If you assign the nopass attribute, the object is not passed at all. This capability is useful for procedures that operate on the class as a whole, rather than on a specific object. Note, though, that the same syntax is used to invoke the procedure as that for procedures having the pass attribute (see Rule 144).

```
procedure, nopass :: Calc
...
call obj%Calc ()
```

## 143. Create generic specifications for type-bound bindings that perform similar tasks but have distinct dummy arguments.

Employing the generic keyword to create a generic binding, you can make two or more type-bound procedures generic, that is, you can invoke them using a common name. This makes the generic specifier, the common name, generic in the same sense as the generic interface block explained in Rule 126, and the same rules that applied there apply with generic bindings. The following type definition shows how this works:

```
module Simple_mod
  type, public :: simple_t
    integer :: int_comp
    real :: real_comp
  contains
    ! no public access to procedures
    private
    procedure :: Set_int_comp
    procedure :: Set_real_comp
    ! public access to generic binding
    generic, public :: Set => Set_int_comp
    generic, public :: Set => Set_real_comp
  end type simple_t
  contains
    ...
    subroutine Set_int_comp (this , passed_int)
      class (simple_t), intent (in out) :: this
      integer, intent (in) :: passed_int
      this%int_comp = passed_int
    end subroutine Set_int_comp
    ... similar code for set_real_comp .
  end module Simple_mod
```

The generic specifier is Set. Here are two calls to it – the first to set the value of the integer component, the second to set the real component:

```
type (simple_t) :: simple_obj
  integer :: int_val
  ...
  call simple_obj%Set (int_val)
  call simple_obj%Set (4.52)
```

## 144. Use procedure pointer components to invoke different subprograms possessing identical interfaces.

In Rule 90 we presented procedure pointers. Here, we introduce procedure pointer components, which are also such pointers. They share much in common with type-bound procedures: the attributes you can assign to them, the syntax you use to invoke them, and the rules you use to govern their behavior. This next example is a complete program called Transaction demonstrating these types of components. Where necessary, comments in the code point out some of the characteristics of procedure components. The term following the keyword procedure in parentheses is designated the *interface-spec*. It can be the name of either an abstract interface or of a specific procedure having an explicit interface. Procedure components share both the pass and nopass attribute with type-bound procedures, and the characteristics of the attribute are identical for both.

## Listing 11.2: Program Transaction

```
module Transaction_mod
implicit none
private
public :: BUY, Execute_op, Print_report, SELL

enum, bind(C)
   enumerator :: NO_OP = 0, BUY, SELL
   enumerator :: BRIEF = 1, DETAIL
end enum

type, public :: transaction_t
   integer :: trans_id, i_op
   character(len=*), allocatable :: trans_name, comment
   real :: amount, price
! procedure component declared with data components,
! not with type-bound procedures.
procedure (Print_type), pointer, private :: &
   Print_ptr => null ()
end type transaction_t

abstract interface
   subroutine Print_type (this)
      import :: transaction_t
      class (transaction_t), intent (in) :: this
   end subroutine Print_type
end interface
```

```
integer , parameter :: NO_OF_OPS = 3, MAX_TRANS = 1000
integer :: id_op = 0, index_current = 0, &
   j_report_level = BRIEF
character (len=*), parameter :: &
   OP_NAMES(0: NO_OF_OPS - 1) = &
   [character(len=5) :: "NO_OP", "BUY", "SELL"]
type (transaction_t), save :: transactions(MAX_TRANS)
contains
function Execute_op (op_name, i_op, op_amount, &
   op_price, op_comment) result (return_id)
character (len=*), intent (in) :: op_name
integer , intent (in) :: i_op
real , intent (in) :: op_amount, op_price
character (len=*), intent (in), optional ::
   op_comment
integer :: return_id
type (transaction_t) :: transaction
return_id = 0
id_op = id_op + 1
transaction = transaction_t (trans_id=id_op, &
   i_op=i_op, trans_name=trim (op_name), &
   comment=null (), &
   amount=op_amount, price=op_price)
if (present (op_comment)) &
   transaction%comment = trim (op_comment)
index_current = index_current + 1
transactions(index_current) = transaction
return_id = id_op
end function Execute_op
subroutine Print_brief (this)
class (transaction_t), intent (in) :: this
write (*, "(A, I0, A)") "id: ", this%trans_id, &
   " name: " // trim (this%trans_name), &
   " operation: " // OP_NAMES(this%i_op)
write (*, "(2(A, F0.3))") " shares: ", this%amount, &
   " price: ", this%price
end subroutine Print_brief
subroutine Print_detail (this)
class (transaction_t), intent (in) :: this
write (*, "(A, I0, A)") "id: ", this%trans_id, &
   " name: " // trim (this%trans_name), &
   " operation: " // OP_NAMES(this%i_op)
write (*, "(2(A, F0.3))") " shares: ", this%amount, &
   " price: ", this%price
if (allocated (this%comment)) &
   write (*, "(A)") "comment: " // trim (this%comment)
end subroutine Print_detail
subroutine Print_report
integer :: j_op
! point procedure component to the appropriate
! procedure.
select case (j_report_level)
case (BRIEF)
forall (j_op=1: index_current) &
   transactions(j_op)%Print_ptr => Print_brief
case (DETAIL)
forall (j_op=1: index_current) &
   transactions(j_op)%Print_ptr => Print_detail
case default
end select
do j_op = 1, index_current
   call transactions(j_op)%Print_ptr ()
end do
end subroutine Print_report
end module Transaction_mod
```

```
program Transaction_demo
use Transaction_mod, only : BUY, Execute_op, &
   Print_report, transaction_t, SELL
implicit none
integer :: id_op
id_op = Execute_op ("AJAX", BUY, 25.2, 3.53)
id_op = Execute_op ("ACME", SELL, 33.3, 8.54, &
   "short sale")
call Print_report
end program Transaction_demo
```

The following is the program output:

```
id: 1 name: AJAX
operation: BUY
shares: 25.200 price: 3.530
id: 2 name: ACME
operation: SELL
shares: 33.300 price: 8.540
```
