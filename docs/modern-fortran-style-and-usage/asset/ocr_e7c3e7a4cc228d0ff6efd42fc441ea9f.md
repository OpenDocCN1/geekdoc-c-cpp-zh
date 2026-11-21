are out of order; in the second call because the first optional dummy argument, o_flg_1, is skipped, that is there is no corresponding actual argument. The third call does not require keywords; they are included to distinguish between the required arguments and the optional ones (see Rule 57).

```
subroutine Calc_energy (this, arg_1, arg_2, o_flg_1, &
    op_err_2)
    type(object_t), intent (in out) :: this
    real, intent (in) :: arg_1
    real, intent (out) :: arg_2
    integer, intent (in), optional :: o_flg_1
    integer, intent (out), optional :: op_err_2
end subroutine Calc_energy
```

```
call Calc_energy (a_object, in_arg, out_arg, &
    op_err_2=err_ind, o_flg_1=switch)
```

```
call Calc_energy (a_object, in_arg, out_arg, &
    op_err_2=err_lnd)
```

```
call Calc_energy (a_object, in_arg, out_arg, &
    o_flg_1=switch, op_err_2=err_ind)
```

Using keywords offers some additional benefits: They enhance the clarity of your code; when you choose good names for dummy arguments, a reader can quickly determine the purpose of passing the various variables to the procedure. Using keywords also forces the compiler to look for an explicit interface to the called routine, which the standard requires when there are optional arguments. The availability of the interface can be either via use association of public procedures in other modules, or through an explicit interface block to an external subprogram, or use association with a module whose sole purpose is to provide interface information (see Rule 48).

And, finally, as arguments are added to the procedure over time, keywords prevent you from inadvertently passing an actual argument to an unintended dummy argument. With this in mind, a more stringent rule you may wish to adopt for references to external subprograms, but not necessarily to module procedures, is to always specify keywords to arguments, whether they are optional or not, thereby forcing the compiler to require access to an explicit interface.

# 61. Use assumed-shape arrays as dummy array arguments in subprograms.

The Fortran 90 standard (see Reference [40]) introduced assumed-shape arrays as a new method of passing arrays of different shapes to subprograms, improving on and supplanting both explicit-shape and assumed-size arrays. The preferred method to pass arrays is to use these assumed-shape arrays. An explicit