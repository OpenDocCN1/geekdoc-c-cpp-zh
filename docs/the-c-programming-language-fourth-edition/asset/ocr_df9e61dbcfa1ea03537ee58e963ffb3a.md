All operations are noexcept

atomic_flag fl;
The value of fl is undefined

ptg10564057

atomic_flag fl {};
Default construct: the value of fl is 0

atomic_flag fl {AT OMIC_FLAG_INIT};
Initialize fl to clear

b=fl.test_and_set()
Set fl and b is fl's old value

b=fl.test_and_set(order)
Set fl and b is fl's old value;
use memory order order

fl.clear()
Clear fl

fl.clear(order)
Clear fl; use memory order order

b=atomic_flag_test_and_set(flp)
Set *flp; b is *flp's old value

b=atomic_flag_test_and_set_explicit(flp,order)